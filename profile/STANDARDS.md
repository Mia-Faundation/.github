# MIA Foundation | Engineering standards

**Edition:** 0.2 · **Date:** 2026-12-12 · **Status:** proposed internal baseline, pending maintainer adoption

These are house standards for new and substantially changed work. They are not international certifications, legal obligations, or claims of existing compliance. Existing project conventions remain valid until a migration is agreed. MUST indicates a requirement for work claiming conformance; SHOULD indicates the default with documented exceptions; MAY indicates an option.

## MIA-STD-0001 — Units and measurement

| Quantity | Canonical storage / interchange | Display / rule |
| --- | --- | --- |
| File size, memory, disk | integer bytes (B) | kB/MB/GB = powers of 1000; KiB/MiB/GiB = powers of 1024 |
| Duration, latency | integer milliseconds (ms); nanoseconds (ns) for high-resolution benchmarks | suffix fields: duration_ms, latency_ns; record actual resolution |
| Timestamp | UTC RFC 3339 string with Z or timezone-aware database timestamp | ISO date YYYY-MM-DD; local timezone only for display |
| Transfer rate | bytes per second (B/s) | bit/s or Mbit/s explicitly labelled when measuring network links |
| CPU / RAM utilization | percent (0–100 for normalized utilization) | distinguish process CPU that can exceed 100% across cores |
| Ratio / probability | fraction (0–1) | percentage = fraction × 100; distinguish _ratio from _pct |
| Temperature / power / energy | °C / W / J | label Wh separately; 1 Wh = 3600 J |
| Frequency | Hz | kHz/MHz/GHz decimal |
| Entropy of byte data | bit/byte | Shannon entropy for byte symbols ranges from 0 to 8 |
| Count / tokens / parameters | integer count | name what is counted; no invented precision |

- MUST label units at API and storage boundaries; do not use ambiguous fields such as size or time.
- MUST distinguish missing measurements from zero. Use a monotonic clock for elapsed time.
- SHOULD benchmark with workload, hardware, OS, toolchain, version, sample count and median; include p95/p99 when enough observations exist. Separate cold/warm runs.
- Example: 12 MiB = 12,582,912 B; 12 MB = 12,000,000 B.

## MIA-STD-0002 — Language and runtime selection

| Language | Preferred use | Selection constraints |
| --- | --- | --- |
| Python | Research, ML, automation, prototypes, API services | Pin interpreter and dependencies; measure bottlenecks before rewriting |
| Go | CLI, network services, portable utilities, VM implementation | Prefer simple interfaces and explicit error handling |
| Rust | Memory-sensitive native components and safety-oriented systems | Use unsafe only with review and documented invariants |
| C / C++ | Native integration, existing engines, low-level APIs | Justify unsafe boundaries; use sanitizers and ownership rules |
| Zig | Experimental native tooling, interop and low-level work | Treat toolchain compatibility and maturity as explicit risks |
| TypeScript / JavaScript | Web UI and web tooling | Prefer TypeScript for new nontrivial code; validate runtime data |
| C# / Kotlin | Platform-specific integrations | Select according to target ecosystem |
| Ren'Py | Visual novels and interactive narrative | Keep narrative logic separate from platform integrations where practical |
| SQL | Persistent data queries and migrations | Parameterize data values, restrict privileges, version schema changes |
| Agor / experimental languages | Language research and controlled experiments | Not a default production dependency without compatibility and reliability evidence |

- MUST record runtime and supported versions per project. Use supported releases rather than mandating one version across all projects.
- MUST document justification for adding a new language to a project: purpose, deployment, maintenance and interfaces.
- SHOULD prefer one primary language per subsystem and reuse existing working implementations. Cross-language interfaces must define encoding, units, error behavior and versioning.
- MUST keep API, data and protocol contracts independent of language where practicable.
- Human language: English for public technical identifiers and default API/error codes; Korean or English for notes and prose, consistent within each document; creative works may use any language. UTF-8 for text.

## MIA-STD-0003 — Library and dependency approval

| Tier | Meaning | Decision |
| --- | --- | --- |
| A | Standard library or vetted built-in facility | Prefer if adequate |
| B | External dependency reviewed for its specific version and purpose | Approved per project after checks |
| C | Experimental, immature or exceptional dependency | Sandbox or documented exception before production |
| D | Disallowed for the proposed use | Unknown provenance, incompatible license, unresolved unacceptable risk, or unnecessary privileged access |

Every external dependency review MUST cover: source and publisher, version, license compatibility, known vulnerabilities, maintenance activity, transitive dependencies, runtime permissions, platform support, and removal/replacement cost. Missing evidence is not a pass. Popularity is not proof of security.

- MUST pin resolved dependencies through the appropriate lockfile or equivalent reproducible mechanism; verify source/checksum where supported.
- MUST not add unreviewed dependencies from arbitrary URLs, floating branches or unverified binaries to release builds.
- SHOULD prefer standard libraries and maintained, focused dependencies. Do not reimplement cryptography merely to avoid dependencies.
- MUST review upgrades and security advisories, record exceptions with owner and expiry, and keep third-party notices.
- Record approval for a specific project and version; approval is not a blanket endorsement.
- Suggested candidates (not approved by this document): Python standard library / FastAPI / NumPy; Go standard library; TypeScript toolchain. Evaluate each for actual need.

## MIA-STD-0004 — Interfaces, naming and formats

- MUST use UTF-8, explicit schema versions for persisted interchange formats, and stable machine-readable error codes.
- Use JSON for service interchange, YAML/TOML for configuration as appropriate, SQL migrations for database structure. Never deserialize untrusted executable objects.
- SHOULD use snake_case for Python and SQL fields, conventional Go identifiers, camelCase for TypeScript variables, PascalCase for types as customary. Follow host ecosystem conventions rather than forcing one syntax everywhere.
- API boundaries MUST specify field types, units, nullability, authentication and limits. Secrets belong in protected environment/secret stores, never source control or logs.
- Use SemVer (MAJOR.MINOR.PATCH) for projects promising a public compatibility contract; document other version schemes explicitly.

## MIA-STD-0005 — Testing and release evidence

- MUST separate unit, integration and system tests; test failure and boundary cases relevant to the subsystem.
- Release records SHOULD include commit ID, toolchain, target, test results, artifact size and cryptographic digest.
- MUST distinguish passed, failed, skipped and not run; avoid claiming coverage or reproducibility without evidence.
- For critical data and archives, test recovery from corruption and interrupted writes in isolated fixtures. Verify restoration, not only backup creation.
- SHOULD use independent validation for security-sensitive changes. A failed or missing required test blocks a conforming release unless a documented exception is accepted.

## MIA-STD-0006 — Security and data stewardship

- MUST use least privilege, parameterized SQL for values, authorization at the trusted server, bounded inputs, and redaction of credentials from logs.
- MUST use reviewed cryptographic implementations; select algorithms by purpose and current standards. A hash is not an encryption method or a signature.
- MUST protect private keys and database credentials, never embed secrets in public clients, and document rotation/recovery.
- MUST respect privacy, access controls, licenses and legitimate deletion requirements. Keep project history independently when authorized; metadata retention does not imply source backup.
- SHOULD verify release signatures/digests and backup restores. No claim of absolute security or permanent retention is permitted.

## MIA-STD-0007 — Standards lifecycle

Standards IDs remain stable; edits increment document revision and record change history. A maintainer reviews proposed, adopted, superseded and withdrawn status. Changes do not automatically rewrite repositories. A project may record a scoped exception with rationale, affected rule, owner, review date and compensating controls. Conformance is a documented review result, not a badge granted by this file.

## MIA-STD-0008 — Performance budgets and evidence grades

Every performance claim MUST identify the target environment, workload, baseline, resource budget and measured outcome. Set project-specific budgets for latency, throughput, memory, disk and startup time rather than declaring one universal speed threshold.

| Grade | Evidence |
| --- | --- |
| E0 | Unmeasured or estimated |
| E1 | Local measurement with documented conditions |
| E2 | Repeatable scripted benchmark with retained raw results |
| E3 | Independently reproduced measurement or verified equivalent environment |

Record median, variability and sample count; compare only comparable workloads. Do not confuse an evidence grade with a speed grade.

## MIA-STD-0009 — Error taxonomy and diagnostic records

Use stable codes of the form MIA-SUBSYSTEM-NNNN, such as MIA-DB-0001 or MIA-VM-0001. Allocate numbers in each subsystem's registry; never reuse a published code for a different meaning.

| Level | Meaning |
| --- | --- |
| DEBUG | Development diagnostics |
| INFO | Normal lifecycle event |
| WARN | Degradation or recoverable anomaly |
| ERROR | A requested operation failed |
| CRITICAL | Core functionality or critical data integrity is at risk |

A diagnostic record SHOULD include UTC time, component, version, error code, correlation ID and sanitized context. Public responses MUST omit secrets, private paths and unnecessary internal details. Distinguish transient from permanent errors; retries MUST be bounded, and writes retried only with appropriate idempotency safeguards.

## MIA-STD-0010 — Repository structure and file stewardship

Suggested directories for new projects: src/ or ecosystem-native source directories; tests/ for verification; docs/ for design and usage; tools/ for development tooling; examples/ for examples; assets/ for licensed resources. Generated output belongs in a separate ignored directory unless intentionally distributed.

Each repository SHOULD have README, license information, dependency manifest, appropriate ignore rules, a build/test guide and documented entry points. Keep local credentials, personal data and temporary machine-specific paths out of Git. Document deviations where an engine or language requires its own layout.

## MIA-STD-0011 — Document and research identifiers

| Prefix | Record |
| --- | --- |
| MIA-STD | Internal standard |
| MIA-RFC | Proposed technical change |
| MIA-ADR | Architecture decision |
| MIA-EXP | Experiment |
| MIA-REP | Research or test report |
| MIA-INC | Incident record |
| MIA-REL | Release record |

Use PREFIX-NNNN with a number allocated in a registry; IDs are immutable, revisions are separate. A record SHOULD include title, author or responsible role, creation date, status, revision and related IDs. Do not publish confidential records solely to satisfy numbering rules.

## MIA-STD-0012 — Compatibility and support

Declare tested OS, architecture, runtime, dependency versions, supported data/protocol versions and minimum requirements. Classify each target as verified, experimental, untested or unsupported. Untested does not mean incompatible. Document backward compatibility, migration instructions, deprecation and rollback behavior. Never infer compatibility only from compilation.

## MIA-STD-0013 — Reliability and recovery

Define acceptable data loss (RPO), recovery time (RTO), and service availability targets per system where relevant; goals are not measured outcomes. Classify impact as R1 (disposable experiment), R2 (recoverable project data), or R3 (critical release or irreplaceable authorized records). R3 work MUST have a documented backup and verified restoration plan before claiming conformance. Use transactional writes or atomic replacement where practical, and test interruption and corruption in isolation. Preserve retention requirements and legitimate deletion rights.

## MIA-STD-0014 — Research and model evaluation

Each experiment SHOULD record hypothesis, method, versions, input provenance, configuration, seed when applicable, environment, raw results and limitations. ML projects MUST distinguish training, validation and test sets when reporting generalization; check data leakage and licensing, report dataset size and task-appropriate metrics. Training loss alone is not a quality guarantee. Record failed and inconclusive experiments as well as successes.

## MIA-STD-0015 — Accessibility and interface design

Do not communicate important status using color alone; use text, symbols or patterns. Provide keyboard access, legible contrast, adjustable or scalable text where practical, and alternatives to essential sound cues and motion where relevant. Document tested accessibility behavior and known limitations. User-facing errors SHOULD explain what happened and safe recovery steps. Do not claim compliance with external accessibility standards without evaluation.

## MIA-STD-0016 — Project maturity and lifecycle

| Grade | Meaning |
| --- | --- |
| M0 | Concept or design |
| M1 | Experimental prototype |
| M2 | Working implementation with basic verification |
| M3 | Release candidate meeting documented acceptance criteria |
| M4 | Maintained release with documented support and verification |

Grades describe evidence, not prestige; a project can regress. Apply grades to a defined version or component, never infer the whole project's maturity from one successful demonstration. Archived and discontinued are separate lifecycle statuses. Maintain a dated assessment and explicitly record unknowns.

## MIA-STD-0017 — Distribution and artifact classification

Classify artifacts as source, debug, test, release or archival. Record platform, version, size in bytes, digest algorithm and digest, build reference, license and signature status where appropriate. A verified signature establishes integrity and signer attribution under the relevant trust assumptions, not absence of defects. Test installation and removal, keep user data separate from replaceable program files, and document offline behavior and any network dependencies.

### Project conformance record template

| Field | Value |
| --- | --- |
| Project / release | |
| Standards revision | |
| Runtime / toolchain | |
| Dependencies / lockfile | |
| Units / protocol | |
| Tests / evidence | |
| Exceptions / review date | |
| Maintainer decision | pending |

### Revision history

| Revision | Date | Change |
| --- | --- | --- |
| 0.1 | 2026-12-12 | Initial proposed engineering baseline |
| 0.2 | 2026-12-12 | Add performance, diagnostics, structure, records, compatibility, reliability, research, accessibility, maturity and distribution standards |

[Back to the foundation profile](README.md)
