# MiniExcelRust benchmark (win-x64)

- Date (UTC): 2026-12-07T13:17:58.7989629Z
- OS: Microsoft Windows 10.0.26100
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
| Cold | MiniExcelV2 | 2229.6 | 650.87 | 1553.13 | 56.49 | 28.93 | 1x |
| Cold | MiniExcelRust | 783.73 | 276.33 | 122.31 | 46.15 | 25.72 | 2.84x |
| Warm | MiniExcelV2 | 4118.76 | 303.41 | 4674.55 | 60.4 | 33.58 | 1x |
| Warm | MiniExcelRust | 2090.81 | 265.63 | 314.35 | 50.23 | 30.19 | 1.97x |

Managed allocation excludes allocations made inside Rust. Peak working set and peak private bytes include the complete process.
