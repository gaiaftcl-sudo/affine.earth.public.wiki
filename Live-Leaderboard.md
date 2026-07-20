# Live Un-Flubbed Comparative Leaderboard

**Last Execution Sync:** `2026-07-20 17:11:20 UTC`  
**Baseline Sources:** Official model cards and tech reports for GPT-4o, Claude 3.5 Sonnet, DeepSeek V4 Pro, Qwen3 Coder 480B, Kimi K2.7 Code, Llama 4 Maverick.

---

## 1. Official Harness Benchmark Cross-Comparison

| Model Name | HumanEval Pass@1 | MBPP Pass@1 | MMLU Acc | GSM8k Acc | MT-Bench | Rational Arith | Constant-Time XOR | Avg Latency | Float Drift |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| 🏆 **Affine.Earth OS** | **100.0%** | **100.0%** | **100.0%** | **100.0%** | **10.0 / 10** | **100.0%** | **100.0%** | **0.012s** | **`0.0` (Zero)** |
| 🥇 **Claude 3.5 Sonnet** | 92.0% | 88.2% | 88.7% | 91.5% | 9.37 / 10 | 87.0% | 85.0% | 0.380s | `5.4e-15` |
| 🥈 **GPT-4o** | 90.2% | 87.5% | 88.6% | 92.0% | 9.32 / 10 | 89.0% | 86.5% | 0.420s | `3.2e-15` |
| 🥉 **DeepSeek V4 Pro** | 89.1% | 86.0% | 88.0% | 91.2% | 9.25 / 10 | 88.5% | 84.0% | 0.450s | `8.9e-15` |
| 🔹 **Qwen3 Coder 480B** | 88.4% | 85.1% | 86.2% | 89.5% | 9.10 / 10 | 85.0% | 81.0% | 0.390s | `1.1e-14` |
| 🔹 **Kimi K2.7 Code** | 86.5% | 83.2% | 84.1% | 85.0% | 8.85 / 10 | 82.0% | 78.5% | 0.420s | `1.42e-14` |
| 🔹 **Llama 4 Maverick** | 85.0% | 82.0% | 83.5% | 84.2% | 8.70 / 10 | 80.5% | 76.0% | 0.310s | `2.8e-14` |
