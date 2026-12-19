## Vinayaka Singh

**Senior engineer in storage, backup and data protection.** 13+ years making
distributed storage reliable at VMware (vSAN) and Commvault, and now building
storage systems from scratch in Go.

- **VMware by Broadcom, vSAN** (2022 to present): Senior Member of Technical
  Staff on the vSAN Functional Verification team.
- **Commvault** (before 2022): Lead Engineer (SDET). Led a team of three on
  deduplication, HyperScale backup, encryption, retention and disaster
  recovery; validated that dedup survived DR and that retention deleted aged
  data without losing anything.
- Root-causes customer issues by reading C++ product code end to end.

---

### Featured: [doppel](https://github.com/vinaysinghts/doppel)
A deduplicating storage platform in Go, built one layer at a time with every
decision measured and written down.

| What | Result (measured on a real 201 GiB folder) |
| --- | --- |
| Parallel duplicate finder | 122 GiB hashed in 10 s; near-linear scaling to 4 workers, ceiling found at ~13 GB/s |
| Profiling before parallelising | Reusing one buffer per worker: **9x faster**, 635x less allocation |
| SHA-256 vs BLAKE3 | BLAKE3 **2.1x faster** per core; prediction was wrong, so it was investigated and recorded |
| FastCDC content-defined chunking | **46.7% saved vs 25.6%** for whole-file dedupe; after a 1-byte insert, **99.8%** of chunks reused vs 0% with fixed-size blocks |

How it's built: a generic worker pool with goroutine-leak tests, optimistic
concurrency checks for files that change mid-scan, golden tests that freeze
the on-disk chunk format, architecture decision records, Mermaid diagrams kept
in sync with the code, and CI on Linux, macOS and Windows builds.

Next: a log-structured chunk store with crash recovery, a B+tree index, an
S3-compatible API, and a Kubernetes operator.

---

### Other projects

| Project | What it is | Stack |
| --- | --- | --- |
| [Grepsy](https://github.com/vinaysinghts/grepsy) (formerly LogLens) | Browser extension for large log files, fully local: regex search, level filters, context lines, bookmarks, `.log.gz` support | TypeScript, Vite, Web Workers, Vitest, GitHub Actions |
| [Duty Free Guide](https://github.com/vinaysinghts/dutyfree-guide) | Cheapest duty-free prices across the airports on your route; daily scrapers plus traveller photos read with on-device OCR | Expo (React Native), Supabase, Python scrapers on GitHub Actions |
| [ats-resume-match](https://github.com/vinaysinghts/ats-resume-match) | AI skill that scores a resume against a job description the way an ATS does, and lists honest gaps | Claude skill (`SKILL.md`) |

---

### Toolbox
**Languages:** Go, Python, TypeScript; read C++ daily for root-causing
**Storage:** vSAN, deduplication, content-defined chunking, backup and DR, replication, retention
**Infrastructure:** Linux, Docker, GitHub Actions; learning Kubernetes and Terraform
**Practices:** test design and automation, benchmarking and profiling, design docs and ADRs

---

**How I work:** measure before optimising, write the decision down, and when
the numbers disagree with my prediction, find out why.
