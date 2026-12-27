# Competitive Programming

*Great things come from hard work and perseverance.*

Personal archive of C++ solutions, contest submissions, algorithm implementations, and reusable templates. Across online judges and contests, I have solved **750+** competitive programming problems and participated in **ICPC 2024**. This repository tracks **373** `.cpp` solution and reference files organized by platform and topic.

## Online Judge Profiles

- **Codeforces:** [almizan](https://codeforces.com/profile/almizan) — max rating `1126`, `504` problems solved
- **CodeChef:** [almizan](https://www.codechef.com/users/almizan) — rating `1592` (Div. 3, `2★`; peak `1594`), `145` problems solved

## Directory Map

| Directory | `.cpp` Files | Breakdown |
| :--- | ---: | :--- |
| [`algorithm/`](./algorithm) | 48 | `RMQ/` (12), `graph/` (10), `dp/` (9), `sorting/` (8), `greedy/` (3), `string matching/` (3), `others/` (2), `trie/` (1) |
| [`atcoder/`](./atcoder) | 4 | `Beginner Contest 392/` (4) |
| [`codechef/`](./codechef) | 20 | 5 contests: `Starters 167` (5), `169` (4), `171` (4), `174` (4), `182` (3) |
| [`codeforces/`](./codeforces) | 256 | `practice/` (190) and `contests/` (66 across 20 contests) |
| [`cses/`](./cses) | 45 | CSES Problem Set solutions |
| **Total** | **373** | Plus 3 `.cph/*.prob` local test-case metadata files |

Root files:

- [`cp_template.txt`](./cp_template.txt) — Copy-paste reference snippets (policy-based ordered set/map/multiset, bit helpers, manual `lower_bound`/`upper_bound`, modular arithmetic, combinatorics, sieve/SPF/divisors/prime factors, Kahn's topological sort, Disjoint Set Union, and polynomial string hashing). It is a reference scratchpad rather than a standalone compilable header.
- [`code-snippet.txt`](./code-snippet.txt) — VS Code snippet JSON (prefix `cpp`) for the base contest template with `<bits/stdc++.h>`, fast I/O, vector `>>`/`<<` operators, common macros, and a multi-test-case `solve()` loop.

## Compile & Run (C++)

```bash
g++ -std=c++17 -O2 -Wall -Wextra "path/to/solution.cpp" -o solution && ./solution
```

Quote paths that contain spaces (for example, contest folders). Solutions use `<bits/stdc++.h>` and occasionally GNU `<ext/pb_ds/...>` extensions, so compile with GNU `g++`. Compiled extensionless executables are ignored by [`.gitignore`](./.gitignore).

## Note

This is a personal archive kept for study and reference; files reflect contest-time and practice implementations and are not packaged as a library.

## License

Licensed under the [MIT License](./LICENSE) © 2024 Md Al Mizan.
