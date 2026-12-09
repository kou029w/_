# web-ai: ブラウザ内LLMのTPSベンチマーク

## 使い方

1. `index.html` を Chrome で開く（`file://` で可。サーバ不要）。
2. 構成を選び「選択した構成を実行」、または「全構成を順次実行」。
3. 初回はモデルをブラウザへダウンロードするため数分かかる。2回目以降はキャッシュを使う。

自動実行: `index.html?auto=<構成ID>` または `index.html?auto=all`。構成IDは `bench` 内の `CONFIGS` を参照。

## 指標

- decode TPS: 1トークン目以降の生成速度（tok/s）。本ベンチの主指標。
- TTFT: 1トークン目までの時間（プロンプト処理込み）。
- e2e TPS: 生成トークン数 ÷ リクエスト全体時間。
- 初回ロード: モデル取得〜初期化まで（ダウンロード込み）。

各構成: 16トークンのウォームアップ → 256トークン生成 × 3回。中央値を採用。温度0、同一プロンプト。

## 対象

| runtime | 版 | 実行経路 | モデル |
|---|---|---|---|
| WebLLM (`@mlc-ai/web-llm`) | 0.2.85 | WebGPU | SmolLM2-360M / Qwen2.5-0.5B / Qwen3.5-0.8B (q4f16, MLC) |
| ONNX Runtime Web（Transformers.js 経由） | `@huggingface/transformers` 4.3.0 | WebGPU | HuggingFaceTB SmolLM2-360M / onnx-community Qwen2.5-0.5B / Qwen3.5-0.8B-Text (q4) |
| LiteRT-LM Web（`@litert-lm/core`） | 0.17.1 | WebGPU | Gemma 4 E2B (.litertlm) |
| wllama（llama.cpp WASM） | 3.6.1 | WebGPU | SmolLM2-360M / Qwen2.5-0.5B (Q4_K_M) / Qwen3.5-0.8B (Q4_0, ggml-org) |

### 注意

- LiteRT.js（`@litertjs/core`）はテンソル入出力のランタイムでLLM生成APIを持たない。LLMを扱うのは LiteRT-LM Web（同じLiteRT系）。
- 対応モデルのうち数百MB級はないため、LiteRT-LM は最小の Gemma 4 E2B（サイズ大）で計測。
- ONNX Runtime Web は直接ではなく Transformers.js 経由（内部で onnxruntime-web を使用）。
- `file://` は cross-origin isolated にならないため、WASM は単一スレッド。マルチスレッド計測には COOP/COEP 付きのローカルサーバが必要。
- ONNX Runtime Web は Transformers.js 4.3.0 が依存する dev 版（`1.31.0-dev.20260914-8d85527a0`）を import map で固定。bare specifier（`onnxruntime-web/webgpu`, `onnxruntime-common`）の解決に必要。
- 各バージョンは公開から2週間以上経過したものに固定（`@litert-lm/core` 0.18.0、`@huggingface/transformers` 4.3.1、`@wllama/wllama` 3.7.0/3.8.1 は新しすぎるため不採用）。
- Decisions API（explainers-by-googlers/decisions-api）は分類・スコアリング用の提案で、テキスト生成ではなく実装もないため対象外。
- Cloudflare/clef（27B, BF16）と Cloudflare/clef-flash（9B, BF16）は decision モデル（質問の選択肢ごとの確率を返す）。ブラウザ向けの配布・WASM/WebGPU実装はなく、Python の joint_schema_model.py が必要なため対象外。
- LiteRT-LM Web 0.17.1 の WebGPU で読めるのは `-gpu.litertlm`（現状 Gemma 4 系のみ）。litert-community の Qwen3-0.6B / Qwen3.5-0.8B / Granite 4.0 350M の `.litertlm` は「Streaming ... is not supported yet」で失敗、Gemma3-1B-IT はライセンス同意制で未認証取得不可、Qwen2.5-0.5B-Instruct は `.task`/`.tflite` のみのため、いずれも除外。
