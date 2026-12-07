# MiniExcelRust benchmark (win-arm64)

- Date (UTC): 2026-12-07T13:18:03.6695251Z
- OS: Microsoft Windows 10.0.26200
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
| Cold | MiniExcelV2 | 2587.63 | 685.11 | 1556.16 | 46.27 | 16.68 | 1x |
| Cold | MiniExcelRust | 746.72 | 245.29 | 116.47 | 34.32 | 12.87 | 3.47x |
| Warm | MiniExcelV2 | 5523.33 | 371.64 | 4677.77 | 49.73 | 20.44 | 1x |
| Warm | MiniExcelRust | 1992.68 | 237.81 | 304.99 | 37.23 | 15.34 | 2.77x |

Managed allocation excludes allocations made inside Rust. Peak working set and peak private bytes include the complete process.
