---
title: "OpenAI Realtime対ElevenAgents実額比較【2026】"
emoji: "🎙️"
type: "tech"
topics: ["ai", "openai", "elevenlabs", "voiceai", "benchmark"]
published: false
---

:::message
この記事は **[CallAgentBench 公式完全版](https://callagentbench.com/ja/guides/openai-realtime-api-vs-elevenlabs-vapi-retell-pricing-2026)** の技術要約版です。インタラクティブ料金シミュレーター・全一次出典・最新実測データは完全版ページで無料公開しています。
:::

STT・LLM・TTSを1つに統合するOpenAI Realtime APIなら音声AI基盤より安くなる——多くの開発者がそう予想します。1分のデモ通話では確かに手頃ですが、8分の長電話になるとキャッシュ無しの音声コンテキスト再送で$0.44/分超へ急騰します。

![OpenAI Realtime API vs ElevenAgents（2026）：キャッシュ無し$0.46/分の正体と実額比較](https://callagentbench.com/charts/openai-realtime-vs-elevenagents-2026.png)

## 30秒でわかる実測結論

- キャッシュ無しの`gpt-realtime`（音声入力$32/1M・出力$64/1M）は通話時間に対して二次関数的に膨張します。毎ターン過去音声を再送信するため、1分通話は$0.14/分、3分は$0.26/分、8〜10分通話では$0.44〜$0.46+/分まで跳ね上がります。
- 線形課金の音声基盤は長電話でも単価が崩れません。ElevenAgents Pro（$0.08/分）＋Gemini 2.5 Flash（$0.0029/分）＋Twilio（$0.0085/分）は常に約$0.091/分で一定となり、8分通話ではキャッシュ無しRealtime比79%削減しつつ90言語超とWorkflowsを備えます。
- OpenAI Realtimeが勝つ条件：プレフィックスを完全固定してPrompt Cachingを85%超命中させ（音声入力キャッシュ単価は`gpt-realtime` $0.40/1M・`mini` $0.30/1Mで97〜98.75%減、実質API+Twilioはminiで約$0.03〜$0.05/分・通常版で約$0.07〜$0.11/分）、自社でSIP/WebSocket基盤を保守できる開発チームに限られます。

## 通話時間別の実質1分単価比較（Twilio米国着信$0.0085/分込）

| 音声AIスタック構成 | 1分通話 | 3分通話 | 5分通話 | 10分通話 |
| :--- | :--- | :--- | :--- | :--- |
| ElevenAgents Pro＋Gemini 2.5 Flash | $0.091/分 | $0.091/分 | $0.092/分 | $0.093/分 |
| OpenAI gpt-realtime-mini（85%超キャッシュ済） | $0.032/分 | $0.036/分 | $0.041/分 | $0.046/分 |
| OpenAI gpt-realtime（85%超キャッシュ済・$0.40/1M） | $0.075/分 | $0.088/分 | $0.098/分 | $0.112/分 |
| Retell AI（標準オールイン構成） | $0.140/分 | $0.140/分 | $0.140/分 | $0.140/分 |
| Vapi AI（基盤＋外部STT/LLM/TTS合算） | $0.160/分 | $0.160/分 | $0.160/分 | $0.160/分 |

## 詳細月額試算：月300件×平均8分のサポート／ヒアリング窓口（月2,400分）

| 項目 | 計算式 | 実測金額 |
| :--- | :--- | :--- |
| ElevenAgents Pro（$99）＋超過1,162分＋Gemini Flash＋Twilio | $99＋(1,162×$0.08)＋(2,400×$0.0029)＋Twilio $21.55 | **$220.47/月** |
| OpenAI gpt-realtime-mini（85%超キャッシュ済＋Twilio・VPS保守別） | 2,400分×約$0.036/分＋Twilio $21.55（＋VPS常駐・SIP保守） | **約$108/月＋保守** |
| Retell AI マネージド構成（線形分従量） | 2,400分×$0.14/分（オールイン） | **$336.00/月** |
| OpenAI gpt-realtime（85%超キャッシュ済＋Twilio・VPS保守別） | 2,400分×約$0.10/分（$0.40/1Mキャッシュ）＋Twilio $21.55 | **約$262/月＋保守** |
| OpenAI gpt-realtime（キャッシュ未設定・生履歴再送） | 2,400分×約$0.44/分＋Twilio $21.55 | **約$1,078/月** |

**結論**: 長時間の現場通話では、ElevenAgents Pro＋Gemini 2.5 Flashがキャッシュ無しOpenAI Realtime比で月$857（79%）安く、キャッシュ済比でも月$257安価。しかもWebSocket保守工数ゼロです。

## OpenAI Realtime プレフィックスキャッシュ維持＆上限カット実装例（TypeScript）

```typescript
// 1. システム指示とツール定義をバイト単位で固定（$32→$0.40/1M・miniは$10→$0.30/1M）。
//    通話中に先頭アイテムを conversation.item.delete で消すとプレフィックスキャッシュが
//    毎ターン全滅するため絶対に避けてください。
const SESSION_CONFIG = {
  model: 'gpt-realtime-mini',
  max_response_output_tokens: 450,
  turn_detection: { type: 'semantic_vad', eagerness: 'medium' },
  truncation: { type: 'retention_ratio', retention_ratio: 0.7 },
};

// 2. 10分上限で安全終了（長電話はテキスト要約を引き継いだ新規セッションへ切替）
const MAX_CALL_MS = 10 * 60 * 1000;
setTimeout(() => handoffOrGracefullyCloseCall(sessionId), MAX_CALL_MS);
```

## よくある実務上の疑問（抜粋3問）

### 2026年現在、OpenAI Realtime APIの電話1分あたり実質料金はいくらですか？

Prompt Cachingと履歴圧縮を実装すれば、`gpt-realtime`はTwilio込で約$0.11〜$0.21/分、`gpt-realtime-mini`は約$0.05〜$0.09/分です。キャッシュ無しで5〜10分話すと$0.36〜$0.46+/分まで膨らみます。

### ElevenAgentsはOpenAI Realtime APIより安いですか？

通常の`gpt-realtime`比では2分超のほぼ全通話でElevenAgentsが割安です。Pro（$0.08/分）＋Gemini Flash（$0.0029/分）＋Twilio（$0.0085/分）は10分通話でも約$0.091/分の定額線形で、Workflowsや無音5%割引も含まれます。

### gpt-realtime-miniがElevenAgentsやRetell AIより安くなるのはどんな場合ですか？

1〜3分の短通話が中心で、すでに自前でTwilio Media Streams／SIPサーバーを運用しており、Prompt Cachingを実装できる開発チームならAPI原価ベースで優位に立てます。

---

## 完全版と無料シミュレーターはこちら

- **全セクション＋インタラクティブ計算機（完全版）**: [OpenAI Realtime API vs ElevenAgents（2026）：キャッシュ無し$0.46/分の正体と実額比較](https://callagentbench.com/ja/guides/openai-realtime-api-vs-elevenlabs-vapi-retell-pricing-2026)
- **MITオープンソース設計図（n8n・Git CLI・自動テスト12選・HMAC検証）**: [CallAgentBench OSS設計図集](https://callagentbench.com/ja/blueprints)
- **AI電話44社 料金シミュレーター＆無料MCPサーバー**: [実質コスト計算機](https://callagentbench.com/ja/calculator) ／ [MCP設定ページ](https://callagentbench.com/ja/mcp)
