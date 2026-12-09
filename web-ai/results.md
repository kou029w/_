# 計測結果（2026-10-08, rev 7）

環境: Chrome 155 / Linux / Intel iGPU (gen-12lp) / WebGPU / crossOriginIsolated=false
条件: 同一プロンプト、温度0、256トークン生成×3回の中央値（ウォームアップ16トークン後）

| runtime | モデル | decode TPS | TTFT | DL量 | 備考 |
|---|---|---|---|---|---|
| WebLLM 0.2.85 | SmolLM2-360M q4f16 | 30.0 | 178 ms | - | |
| WebLLM 0.2.85 | Qwen2.5-0.5B q4f16 | 27.6 | 114 ms | - | |
| WebLLM 0.2.85 | Qwen3.5-0.8B q4f16 | 15.4 | 257 ms | - | |
| ORT Web (Transformers.js 4.3.0) | SmolLM2-360M q4 | 27.2 | 855 ms | 390 MB | |
| ORT Web (Transformers.js 4.3.0) | Qwen2.5-0.5B q4 | 8.1 | 855 ms | 793 MB | |
| ORT Web (Transformers.js 4.3.0) | Qwen3.5-0.8B q4 | 12.0 | 958 ms | 570 MB | |
| LiteRT-LM 0.17.1 | Gemma 4 E2B | 14.2 | 422 ms | - | ロード63秒、モデル大 |
| wllama 3.6.1 (WebGPU) | SmolLM2-360M Q4_K_M | 16.7 | 124 ms | 271 MB | |
| wllama 3.6.1 (WebGPU) | Qwen2.5-0.5B Q4_K_M | (15.0) | 141 ms | 491 MB | 出力破綻 |
| wllama 3.6.1 (WebGPU) | Qwen3.5-0.8B Q4_0 | - | - | 563 MB | 思考出力が別フィールドで未計数 |

WASM (CPU) 構成はタブがクラッシュするため除外。
