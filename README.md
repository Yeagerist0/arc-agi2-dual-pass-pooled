# ARC-AGI-2 Dual-Pass Pooled

Bronze medal solution, [ARC Prize 2026 (ARC-AGI-2)](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-2) — team placed 190th of 3,543.

Qwen3-4B grid model with per-task LoRA test-time training, Turbo DFS decoding, two independent passes (different seeds) pooled by `score_kgmon`, plus a CPU symbolic pre-pass that injects certified leave-one-out solutions ahead of the model's own guesses.

Derived from public notebooks by Koushik Rudra (Failed in AIMO), mikelou1 (GPU-resident DFS patch), Yusuke Togashi (fair-share scheduling), Luxshan Thavarasa (dual-pass pooling) and Mayank Raj (symbolic LOO pre-pass, combined pipeline). Model and flash-patch by sorokin.

Submitted as a private Kaggle kernel; published here for the record.
