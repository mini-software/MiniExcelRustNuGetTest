# MiniExcelRust benchmark (linux-x64)

- Date (UTC): 2026-12-07T13:18:07.3351117Z
- OS: Ubuntu 26.04.1 LTS
- Architecture: X64
- .NET SDK: 11.0.100
- Target framework: net10.0
- .NET runtime: .NET 10.0.15
- Baseline: MiniExcel 2.0.0-preview.4
- Candidate: MiniExcelRust 0.1.0-preview.2
- Workbook: 100000 rows x 10 columns
- Iterations: 5 fresh processes per runtime and scenario

| Scenario | Runtime | Elapsed (ms) | First row (ms) | Managed allocation (MB) | Peak working set (MB) | Peak private (MB) | Speedup |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Cold | MiniExcelV2 | 2844.71 | 1026.36 | 1553.73 | 75.95 | 132.98 | 1x |
| Cold | MiniExcelRust | 1288.55 | 390.14 | 113.54 | 60.56 | 126.32 | 2.21x |
| Warm | MiniExcelV2 | 6059.72 | 594.42 | 4674.55 | 79.08 | 132.82 | 1x |
| Warm | MiniExcelRust | 3418.52 | 380.65 | 304.99 | 64.66 | 130.36 | 1.77x |

Managed allocation excludes allocations made inside Rust. Peak working set and peak private bytes include the complete process.
