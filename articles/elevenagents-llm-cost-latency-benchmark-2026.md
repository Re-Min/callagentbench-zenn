---
title: "ElevenAgents LLM別料金・遅延実測【2026・Flash対GPT】"
emoji: "⚡"
type: "tech"
topics: ["ai", "llm", "elevenlabs", "gemini", "voiceai"]
published: true
---

:::message
この記事は **[CallAgentBench 公式完全版](https://callagentbench.com/ja/guides/elevenagents-llm-cost-latency-benchmark-gemini-gpt-claude-2026)** の技術要約版です。インタラクティブ料金シミュレーター・全一次出典・最新実測データは完全版ページで無料公開しています。
:::

ElevenAgentsの基盤単価$0.08/分だけを見て設計すると落とし穴にはまります。重いLLMを選んだり4,000トークンの長文プロンプトを毎ターン再送すると、月額は$100以上跳ね上がり1.5秒の無音で顧客が離脱します。

![ElevenAgents LLM別料金・遅延実測（2026）：Gemini 2.5 Flash（$0.0029/分）vs Qwen・GPT・Claude](https://callagentbench.com/charts/elevenagents-llm-cost-latency-2026.png)

## 30秒でわかる実測結論

- Gemini 2.5 Flash（$0.0029/分・270分でわずか$0.78・約280ms）や公式ホスト型Qwen3.6-35B（約$0.005/分）を選べば、LLM費は請求総額の3〜6%に収まります（上位推論モデルは40〜58%を占有）。
- Eleven v4 TurboのExpressive Mode（中位遅延約100ms・90言語超・Audio Tags・Scribe v2 Realtime発話検知）は追加TTS料金$0です。ElevenAgentsは全TTSモデル共通の$0.08/分で課金されます。
- 公式ドキュメントで確認された見落としやすい2大節約仕様：通話中の無音区間は通常単価の5%のみ課金され、同時枠超過時に働くCall Queueingの待機時間も$0（通話時間カウント外）です。

## ElevenAgents LLM別コスト・遅延比較表（月1,500分・SIP別）

| モデル帯（標準／ホスト） | LLM目安/分 | TTFT目安 | 1,500分LLM費 | 基盤込月額 | 最適な実運用用途 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Gemini 2.5 Flash / Lite | $0.0029 | 約280ms | $4.35 | $124/月 | 標準AI受付・空き枠案内 |
| Qwen3.6-35B / DeepSeek Flash | $0.0050 | 約320ms | $7.50 | $128/月 | 公式ホスト型・多言語対応 |
| GPT-5 Nano / GPT-4.1 Mini | $0.0120 | 約420ms | $18.00 | $138/月 | 厳格JSON・予約Webhook連携 |
| Claude Haiku / GPT-5 Mini | $0.0220 | 約520ms | $33.00 | $153/月 | 表現制約の厳しい案内業務 |
| Claude Sonnet / GPT-5 上位 | $0.0650 | 約950ms | $97.50 | $218/月 | Workflowsの高度分岐ノード限定 |

## 実測計算：月1,500分（ElevenAgents Pro $99）でのGemini Flash対上位LLM総額差

| 項目 | 計算式 | 実測金額 |
| :--- | :--- | :--- |
| 基盤利用料（Pro $99・無音割引後） | 実質1,286分 → $99＋超過48分×$0.08 | **$102.84** |
| Twilio米国番号＋着信回線 | $1.15＋1,500分×$0.0085 | **$13.90** |
| 案A：Gemini 2.5 Flash選択時 | $102.84＋$13.90＋$4.35 | **$121.09/月（$0.081/分）** |
| 案B：上位Sonnet / GPT-5選択時 | $102.84＋$13.90＋$97.50 | **$214.24/月（$0.143/分）** |

**結論**: 月1,500分運用ではGemini 2.5 Flashへ切り替えるだけで月$93.15（年$1,118）節約でき、応答遅延も約670ms改善します。なおセクション1の$124（SIP別・無音割引0%）より本試算$121.09（SIP込）が安いのは、15%無音割引で基盤費が$17.12下がりTwilio SIP（$13.90・Media Streams経由時は別途+$0.0044/分）を上回るためです。

## よくある実務上の疑問（抜粋3問）

### ElevenAgentsの$0.08/分にLLM利用料は含まれていますか？

いいえ、別課金（クレジット控除）です。ただしGemini 2.5 Flashを選べば+$0.0029/分（270分で約$0.78）と極めて安価で、上位モデルの$0.045〜$0.11/分とは20倍以上の差がつきます。

### Eleven v4 TurboやExpressive Modeを有効にすると分単価が上がりますか？

いいえ。公式仕様上、TTSモデル別の追加料金はなく、Eleven v4 Turbo（中位遅延約100ms・90言語超・Audio Tags対応）も$0.08/分のまま利用できます。

### ElevenAgentsの無音区間5%割引とはどのような仕組みですか？

公式コスト最適化ガイドによると、通話中の無音区間ではモデル推論を抑制し、該当時間の課金を通常分単価の5%のみへ自動減額する仕様です。

---

## 完全版と無料シミュレーターはこちら

- **全セクション＋インタラクティブ計算機（完全版）**: [ElevenAgents LLM別料金・遅延実測（2026）：Gemini 2.5 Flash（$0.0029/分）vs Qwen・GPT・Claude](https://callagentbench.com/ja/guides/elevenagents-llm-cost-latency-benchmark-gemini-gpt-claude-2026)
- **AI電話44製品の月額実額を一括比較**: [CallAgentBench 実質コスト計算機](https://callagentbench.com/ja/calculator)
- **一次出典・公式料金表リンク一覧**: 完全版ページ末尾の「Primary Sources」に全件掲載
