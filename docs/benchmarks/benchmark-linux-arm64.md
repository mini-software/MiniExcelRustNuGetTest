# MiniExcelRust benchmark (linux-arm64)

- Date (UTC): 2026-12-07T13:18:06.2073106Z
- OS: Ubuntu 24.04.5 LTS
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
| Cold | MiniExcelV2 | 3538.09 | 1050.82 | 1555.64 | 123.89 | 179.55 | 1x |
| Cold | MiniExcelRust | 1052.02 | 330.3 | 113.18 | 108.32 | 177.35 | 3.36x |
| Warm | MiniExcelV2 | 8086.54 | 571.38 | 4674.19 | 128.05 | 183.5 | 1x |
| Warm | MiniExcelRust | 2738.59 | 322.79 | 304.99 | 111.58 | 177.46 | 2.95x |

Managed allocation excludes allocations made inside Rust. Peak working set and peak private bytes include the complete process.
