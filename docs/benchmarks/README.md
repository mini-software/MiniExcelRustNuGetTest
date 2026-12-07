# Cross-platform benchmark results

Last updated (UTC): 2026-12-07 13:28:10

Each platform validates every returned row and cell before timing equivalent queries in alternating fresh processes.

| RID | Scenario | .NET runtime | MiniExcel | MiniExcel (ms) | MiniExcelRust (ms) | Speedup | Allocation reduction | Working-set reduction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| [linux-arm64](benchmark-linux-arm64.md) | Cold | .NET 10.0.15 | 2.0.0-preview.4 | 3538.09 | 1052.02 | 3.36x | 92.7% | 12.6% |
| [linux-arm64](benchmark-linux-arm64.md) | Warm | .NET 10.0.15 | 2.0.0-preview.4 | 8086.54 | 2738.59 | 2.95x | 93.5% | 12.9% |
| [linux-x64](benchmark-linux-x64.md) | Cold | .NET 10.0.15 | 2.0.0-preview.4 | 2844.71 | 1288.55 | 2.21x | 92.7% | 20.3% |
| [linux-x64](benchmark-linux-x64.md) | Warm | .NET 10.0.15 | 2.0.0-preview.4 | 6059.72 | 3418.52 | 1.77x | 93.5% | 18.2% |
| [osx-arm64](benchmark-osx-arm64.md) | Cold | .NET 10.0.15 | 2.0.0-preview.4 | 2982.18 | 1267.31 | 2.35x | 92.5% | 29.9% |
| [osx-arm64](benchmark-osx-arm64.md) | Warm | .NET 10.0.15 | 2.0.0-preview.4 | 5149.85 | 3465.4 | 1.49x | 93.5% | 29.9% |
| [osx-x64](benchmark-osx-x64.md) | Cold | .NET 10.0.15 | 2.0.0-preview.4 | 6948.29 | 3175.83 | 2.19x | 93% | 24.6% |
| [osx-x64](benchmark-osx-x64.md) | Warm | .NET 10.0.15 | 2.0.0-preview.4 | 16907.36 | 8283.56 | 2.04x | 93.5% | 24.8% |
| [win-arm64](benchmark-win-arm64.md) | Cold | .NET 10.0.15 | 2.0.0-preview.4 | 2587.63 | 746.72 | 3.47x | 92.5% | 25.8% |
| [win-arm64](benchmark-win-arm64.md) | Warm | .NET 10.0.15 | 2.0.0-preview.4 | 5523.33 | 1992.68 | 2.77x | 93.5% | 25.1% |
| [win-x64](benchmark-win-x64.md) | Cold | .NET 10.0.15 | 2.0.0-preview.4 | 2229.6 | 783.73 | 2.84x | 92.1% | 18.3% |
| [win-x64](benchmark-win-x64.md) | Warm | .NET 10.0.15 | 2.0.0-preview.4 | 4118.76 | 2090.81 | 1.97x | 93.3% | 16.8% |

Managed allocation excludes allocations made inside Rust. Each linked report includes peak process memory and environment metadata; the adjacent JSON contains every raw iteration and input hash.
