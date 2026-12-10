## `// quant research, systems, applied ML`

CS undergrad at Woxsen, based in Bangalore. I build low-level software and test trading ideas.

### `01` Selected work

| Repo | What it is |
| :--- | :--- |
| **[prediction-market-microstructure](https://github.com/RealNarcissus/prediction-market-microstructure)**<br>`Python` `polars` `scikit-learn` | Fair value and isotonic calibration for 5m/15m crypto Up/Down binaries. +7.98¢/trade in backtest; −2.22¢/trade over 15 days of live paper trading. Retired by a rule written before the window opened. |
| **[hengseng](https://github.com/RealNarcissus/hengseng-sentiment-agent)**<br>`Python` `DuckDB` `LLM extraction` | Cross-exchange sentiment and price engine for 10 HKEX/KRX equities. The hourly sentiment signal showed no out-of-sample edge; nine daily multi-sleeve profiles now run in a live $0 paper tournament. |
| **[Foreman](https://github.com/RealNarcissus/Foreman)**<br>`Python` `CI` `CodeQL` `review` | What agent delivery gates cost and catch, measured over 180 runs. No change escaped a gate and later failed the hidden oracle; every rejection came from review, and two reviewers disagreed on half the changes they both saw. |
| **[neurocast](https://github.com/RealNarcissus/neurocast)**<br>`PyTorch` `RNN/LSTM/GRU` | Neural dynamics on a full fruit fly connectome. Fifteen configurations, three architectures, best Pearson r = 0.0028. A null, with the diagnostics that explain it. |
| **[macRun](https://github.com/RealNarcissus/macRun)**<br>`C++20` `Obj-C` | Unmodified macOS Electron apps on Linux. Mach-O parser written from scratch; 20,011 lines. |
| **[Rune](https://github.com/RealNarcissus/Rune)**<br>`Go` `LMDB` `Svelte` | Keyboard-first file search for Linux. Prefix tries over LMDB; a million paths in 9.6 ms. |
| **[tmac](https://github.com/RealNarcissus/tmac)**<br>`Python` `QEMU/KVM` `QMP` `MCP` | Terminal-first control plane for macOS VMs on Linux: QEMU/KVM and QMP instead of Apple's Virtualization.framework, with an MCP computer-use surface. v0.2.0. |
| **[mantel](https://github.com/RealNarcissus/mantel)**<br>`Python` `GTK4` `libadwaita` | Native GTK4 desktop for local agents. Tool approvals are enforced before execution; plugins run out of process behind a per-call timeout and an audit log. v0.1.0. |

### `02` Currently

hengseng is the newest: a cross-exchange engine whose hourly signal showed no out-of-sample edge, now
running nine daily multi-sleeve profiles in a live paper tournament. Next: an order-book engine in C++
with latency benchmarks.

### `03` Environment

`Arch Linux` · `C++20` · `Go` · `Rust` · `Python / PyTorch`<br>[anishmishra.qdev@gmail.com](mailto:anishmishra.qdev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anish-mishra-qdev/)
