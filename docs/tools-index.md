# DevForge Tools Catalog

A comprehensive reference for all CLI utilities and libraries included in DevForge.

## Categories Summary

| Category | Tool | Language | Primary Purpose |
| :--- | :--- | :--- | :--- |
| **Git** | `commit_formatter.py` | Python 3 | Validates and generates Conventional Commit messages |
| **Git** | `branch_cleaner.py` | Python 3 | Prunes merged and stale local git branches safely |
| **Python** | `file_organizer.py` | Python 3 | Categorizes messy directories by file extension |
| **Python** | `duplicate_finder.py` | Python 3 | Discovers byte-identical files using SHA-256 chunk hashing |
| **JavaScript** | `env_validator.js` | Node.js | Audits `.env` configurations against template definitions |
| **JavaScript** | `api_tester.js` | Node.js | Validates REST endpoints, latency bounds, and response fields |
| **C++** | `benchmark_runner.hpp` | C++14 | Nanosecond-resolution benchmarking harness with statistics |
| **C++** | `input_generator.cpp` | C++14 | Fuzzing & algorithmic test data generator (trees, arrays) |
| **Productivity** | `code_stats.py` | Python 3 | Multi-language SLOC, comment, and blank line analyzer |
| **Productivity** | `json_toolkit.py` | Python 3 | Prettifier, key flattener, and semantic JSON differ |
| **Productivity** | `project_scaffolder.py` | Python 3 | Scaffolds Python, JS, and C++ project templates |

---

## Detailed Usage Guides

### Git: `commit_formatter.py`
- **Validate existing message**:
  ```bash
  python tools/git/commit_formatter.py validate "feat(api): add endpoint"
  ```
- **Format interactively**:
  ```bash
  python tools/git/commit_formatter.py format --type fix --scope cache --description "invalidate stale session keys"
  ```

### Python: `duplicate_finder.py`
- **Scan directory for redundant files**:
  ```bash
  python tools/python/duplicate_finder.py ./assets --min-size 1024
  ```
- **Export duplicate map to JSON**:
  ```bash
  python tools/python/duplicate_finder.py ./assets --json > duplicates.json
  ```

### JavaScript: `api_tester.js`
- **Quick endpoint health check**:
  ```bash
  node tools/javascript/api_tester.js https://httpbin.org/get --status 200 --max-latency 1500
  ```

### C++: `benchmark_runner.hpp`
- **Include in any C++ project**:
  ```cpp
  #include "tools/cpp/benchmark_runner.hpp"

  devforge::BenchmarkSuite suite("Sorting Algorithms");
  suite.register_benchmark("std::sort", [&]() {
      // Benchmark code here
  });
  suite.print_summary();
  ```

<!-- last_synced: 2026-11-20T22:45:49.084253 -->

<!-- last_code_stats_audit: 2026-12-30 -->

<!-- task verified: docs-docs-tools-index-sync-20261123_054904-3 at 2026-11-26T17:49:08.997935 -->

<!-- task verified: docs-docs-tools-index-sync-20261124_025935-3 at 2026-11-27T00:44:20.728755 -->

<!-- task verified: docs-docs-tools-index-sync-20261126_174903-3 at 2026-11-28T00:10:58.652898 -->

<!-- task verified: docs-docs-tools-index-sync-20261127_004417-3 at 2026-11-28T00:11:02.910399 -->

<!-- task verified: docs-docs-tools-index-sync-20261128_001055-3 at 2026-11-29T22:49:14.688184 -->

<!-- task verified: docs-docs-tools-index-sync-20261129_224909-3 at 2026-12-01T07:11:27.459330 -->

<!-- task verified: docs-docs-tools-index-sync-20261201_071123-3 at 2026-12-03T18:24:00.900557 -->

<!-- task verified: docs-docs-tools-index-sync-20261203_182357-3 at 2026-12-04T23:27:34.460483 -->

<!-- task verified: docs-docs-tools-index-sync-20261204_232730-3 at 2026-12-04T23:27:37.667229 -->

<!-- task verified: docs-docs-tools-index-sync-20261206_225246-3 at 2026-12-06T22:52:51.356705 -->

<!-- task verified: docs-docs-tools-index-sync-20261208_051916-3 at 2026-12-08T05:19:25.422098 -->

<!-- task verified: docs-docs-tools-index-sync-20261209_020157-3 at 2026-12-09T02:02:04.621169 -->

<!-- task verified: docs-docs-tools-index-sync-20261211_081028-3 at 2026-12-11T08:10:32.843144 -->

<!-- task verified: docs-docs-tools-index-sync-20261213_063414-3 at 2026-12-14T06:39:54.272764 -->

<!-- task verified: docs-docs-tools-index-sync-20261214_063948-3 at 2026-12-14T06:39:58.533249 -->

<!-- task verified: docs-docs-tools-index-sync-20261216_074446-3 at 2026-12-16T23:11:24.288321 -->

<!-- task verified: docs-docs-tools-index-sync-20261216_231117-3 at 2026-12-18T20:44:25.983530 -->

<!-- task verified: docs-docs-tools-index-sync-20261217_204201-3 at 2026-12-19T19:56:14.530745 -->

<!-- task verified: docs-docs-tools-index-sync-20261218_204419-3 at 2026-12-19T19:56:17.358484 -->

<!-- task verified: docs-docs-tools-index-sync-20261219_195609-3 at 2026-12-20T20:14:41.866244 -->

<!-- task verified: docs-docs-tools-index-sync-20261220_201439-3 at 2026-12-22T21:38:12.457044 -->

<!-- task verified: docs-docs-tools-index-sync-20261222_213808-3 at 2026-12-24T21:24:01.610361 -->

<!-- task verified: docs-docs-tools-index-sync-20261223_212702-3 at 2026-12-25T21:27:42.655802 -->

<!-- task verified: docs-docs-tools-index-sync-20261224_212359-3 at 2026-12-25T21:27:45.140652 -->

<!-- task verified: docs-docs-tools-index-sync-20261225_212741-3 at 2026-12-26T20:15:55.361858 -->

<!-- task verified: docs-docs-tools-index-sync-20261226_201554-3 at 2026-12-27T20:53:14.967402 -->

<!-- task verified: docs-docs-tools-index-sync-20261227_205311-3 at 2026-12-29T00:43:36.263830 -->

<!-- task verified: docs-docs-tools-index-sync-20261229_004331-3 at 2026-12-29T22:19:52.365312 -->

<!-- task verified: docs-docs-tools-index-sync-20261229_221949-3 at 2026-12-30T23:35:59.904539 -->
