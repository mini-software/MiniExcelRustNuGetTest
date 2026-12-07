# MiniExcelRust benchmark (osx-arm64)

- Date (UTC): 2026-12-07T13:28:10.9494130Z
- OS: macOS 26.7.2
- Architecture: Arm64
- .NET SDK: 11.0.100
- Target framework: net10.0
- .NET runtime: .NET 10.0.15
- Baseline: MiniExcel 2.0.0-preview.4
- Candidate: MiniExcelRust 0.1.0-preview.2
- Workbook: 100000 rows x 10 columns
- Iterations: 5 fresh processes per runtime and scenario

| Scenario | Runtime | Elapsed (ms) | First row (ms) | Managed allocation (MB) | Peak working set (MB) | Peak private (MB) | Speedup |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Cold | MiniExcelV2 | 2982.18 | 1089.33 | 1542.06 | 78.03 | 0 | 1x |
| Cold | MiniExcelRust | 1267.31 | 368.98 | 115.38 | 54.73 | 0 | 2.35x |
| Warm | MiniExcelV2 | 5149.85 | 573.79 | 4675.14 | 79.15 | 0 | 1x |
| Warm | MiniExcelRust | 3465.4 | 332.19 | 304.99 | 55.52 | 0 | 1.49x |

Managed allocation excludes allocations made inside Rust. Peak working set and peak private bytes include the complete process.
