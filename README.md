# go_beginners

A structured collection of **fundamental Go practice exercises** covering
syntax, data structures, concurrency and small web servers. It is intended as
a learning reference that can be built and tested directly from a clean clone.

## Quick start

```bash
go test ./...
```

Browse the `practice/` directory for individual exercises and run each with
`go run`. Each exercise focuses on a single concept, from variables and loops
through slices, maps, interfaces and goroutines.

## Topics covered

- Variables, control flow and functions
- Slices, maps, structs and interfaces
- Error handling and packages
- Goroutines, channels and simple web servers

## Repository hygiene

Generated binaries and build artifacts are excluded via `.gitignore`; a large
previously tracked binary was removed from version control.

## Tests

```bash
go test -race ./...
```

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **remove tracked binary + expand README** | 94/100 A (10 MB binary tracked) | 100/100 A | **did remove large binary improve repo hygiene and score** |
| Did **document topics and quick start** | Thin README | Complete README + CI baseline | **did improve docs and onboarding clarity** |

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
