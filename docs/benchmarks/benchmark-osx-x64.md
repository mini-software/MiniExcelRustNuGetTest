# MiniExcelRust benchmark (osx-x64)

- Date (UTC): 2026-12-07T13:21:05.6725270Z
- OS: macOS 15.7.9
- Architecture: X64
- .NET SDK: 10.0.404
- Target framework: net10.0
- .NET runtime: .NET 10.0.15
- Baseline: MiniExcel 2.0.0-preview.4
- Candidate: MiniExcelRust 0.1.0-preview.2
- Workbook: 100000 rows x 10 columns
- Iterations: 5 fresh processes per runtime and scenario

| Scenario | Runtime | Elapsed (ms) | First row (ms) | Managed allocation (MB) | Peak working set (MB) | Peak private (MB) | Speedup |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Cold | MiniExcelV2 | 6948.29 | 1992.9 | 1555.17 | 43.49 | 0 | 1x |
| Cold | MiniExcelRust | 3175.83 | 1076.69 | 108.81 | 32.82 | 0 | 2.19x |
| Warm | MiniExcelV2 | 16907.36 | 1250.71 | 4675.22 | 43.49 | 0 | 1x |
| Warm | MiniExcelRust | 8283.56 | 1024.89 | 304.99 | 32.7 | 0 | 2.04x |

Managed allocation excludes allocations made inside Rust. Peak working set and peak private bytes include the complete process.
