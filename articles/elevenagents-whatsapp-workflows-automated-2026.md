---
title: "ElevenAgents WhatsApp・Workflows・自動テスト手順"
emoji: "💬"
type: "tech"
topics: ["ai", "elevenlabs", "whatsapp", "voiceai", "testing"]
published: false
---

:::message
この記事は **[CallAgentBench 公式完全版](https://callagentbench.com/ja/guides/elevenagents-whatsapp-workflows-automated-tests-guide-2026)** の技術要約版です。インタラクティブ料金シミュレーター・全一次出典・最新実測データは完全版ページで無料公開しています。
:::

多くの導入記事は依然として「1本の長文プロンプトを1つの電話番号に繋ぐだけ」の構成にとどまっています。しかし現場では顧客からWhatsAppのボイスメモが届いたり、通話途中で例外対応が発生したりと、単一プロンプトでは破綻しがちです。

![ElevenAgentsでWhatsApp音声・チャットAI受付＋Workflows＋自動テストを構築する完全手順（2026）](https://callagentbench.com/charts/elevenagents-whatsapp-workflows-2026.png)

## 30秒でわかる実測結論

- 単一のElevenAgents設定でWhatsAppの受発信音声通話に加え、テキスト・画像・引用返信・ボイスメモへの音声返信まで一括対応。チャットは既定15分の「無操作時のみ終了」設計のため、やり取り途中で強制切断されません。
- 視覚Workflowsを使えば長大で壊れやすい単一プロンプトから脱却でき、条件分岐ノード・専用プロンプトとツールを持つ`override_agent`サブエージェント・有人エスカレーションを明示設計し、`elevenlabs agents pull`でGit管理できます。
- 無料枠（15分）は音質確認で即尽きます。Starter（$6/月・75分）およびCreator（$22/月・275分）の時点で既に$0.08/分単価で自動テスト検証でき、Pro（$99/月）で本番向けの1,238分枠と20同時通話を解放できます。

## ElevenAgents内蔵の3大自動テスト種別（管理画面・CLI・API対応）

| テスト種別 | 本番前に検証できる対象 | 現場での具体例 |
| :--- | :--- | :--- |
| Simulation Testing | AI模擬顧客との複数ターン会話が最終ゴールに到達するか | 日時を2回変更するせっかちな顧客でも二重予約せず正しく確定 |
| Next Reply（シナリオ） | 特定ターンでの回答品質・Expressiveトーン・法令告知遵守 | 怒った顧客に対し落ち着いた口調で共感し、権限外の返金約束をしない |
| Tool Call Testing | 呼び出すツール名とJSON引数の厳密な一致 | 「来週火曜15時」の発話から`book_slot`へ正確なISO日時パラメータを渡す |

## ElevenAgents プラン別キャパシティ＆月額総コスト試算（PSTN電話＋WhatsApp＋Gemini Flash）

| 項目 | 計算式 | 実測金額 |
| :--- | :--- | :--- |
| Starter（$6/月・75分・6同時枠）— 初期構築・テスト検証用 | $6基本＋Gemini Flash約$0.22＋Twilio $1.79（月30件想定） | **約$8.01/月** |
| Creator（$22/月・275分・10同時枠）— 個人事業・ソフトローンチ | $22基本＋Gemini Flash約$0.80＋Twilio $3.49（月110件想定） | **約$26.29/月** |
| Pro（$99/月・1,238分・20同時枠）— 本番SMB・サポート窓口の王道 | $99基本＋Gemini Flash約$3.59＋Twilio $11.67（月495件想定） | **約$114.26/月** |
| Scale（$299/月・3,738分・30同時枠）— 多店舗・代理店プール運用 | $299基本＋Gemini Flash約$10.84＋Twilio $32.92（月1,495件想定） | **約$342.76/月** |

**結論**: 月約495件を$114/月で捌くProプランは、パート受付採用（月20〜30万円）や留守電離脱による機会損失と比べ圧倒的な投資回収力を持ちます。上位規模は[月1,000件ランキング](https://callagentbench.com/ja/volumes/1000-calls)も確認してください。

## ElevenAgents 複数ノードWorkflow JSON構成例（`elevenlabs agents pull`取得形式）

```json
{
  "workflow": {
    "nodes": {
      "start_node": { "type": "start", "edge_order": ["to_triage"] },
      "triage_agent": {
        "type": "override_agent",
        "label": "一次トリアージ担当",
        "additional_prompt": "予約希望・請求相談・緊急の有人取次を分類し、該当ノードへ遷移。",
        "edge_order": ["to_booking", "to_human_transfer"]
      },
      "booking_agent": {
        "type": "override_agent",
        "label": "予約確定サブエージェント",
        "additional_prompt": "必ずcheck_slotsツールで空き枠を照会してから案内。推測で日時を提示禁止。",
        "edge_order": ["to_end"]
      },
      "end_node": { "type": "end" }
    }
  }
}
```

## よくある実務上の疑問（抜粋3問）

### 1つのElevenAgents設定でWhatsAppの音声通話とテキストチャットの両方に対応できますか？

はい。WhatsApp Business番号をインポートしMeta側で通話設定を有効にすれば、単一エージェントが同じKnowledge Base・Workflowsのまま音声通話・テキスト・画像・ボイスメモすべてに対応します。

### 顧客がWhatsAppでボイスメモを送ってきた場合、ElevenAgentsはどう返信しますか？

標準設定では「Enable audio message response」がONになっており、自然な音声ボイスメモで自動返信します。番号ごとの設定でオフにすればテキスト返信へ固定することも可能です。

### Expressive ModeやAudio Tagsを使うと分単価が割増になりますか？

いいえ。ElevenAgentsは選択するTTSモデルに関わらず同一の基盤単価（Pro $0.08/分）で課金されるため、Eleven v4 TurboのExpressive ModeやAudio Tagsを追加TTS費$0で利用できます。

---

## 完全版と無料シミュレーターはこちら

- **全セクション＋インタラクティブ計算機（完全版）**: [ElevenAgentsでWhatsApp音声・チャットAI受付＋Workflows＋自動テストを構築する完全手順（2026）](https://callagentbench.com/ja/guides/elevenagents-whatsapp-workflows-automated-tests-guide-2026)
- **MITオープンソース設計図（n8n・Git CLI・自動テスト12選・HMAC検証）**: [CallAgentBench OSS設計図集](https://callagentbench.com/ja/blueprints)
- **AI電話44社 料金シミュレーター＆無料MCPサーバー**: [実質コスト計算機](https://callagentbench.com/ja/calculator) ／ [MCP設定ページ](https://callagentbench.com/ja/mcp)
