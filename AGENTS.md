# Repository instructions

Maintain the source preparation boundary described in `README.md`. `formal-logos` owns its authoritative source and passage records and formal research semantics; do not introduce a dependency from it to this project. Mirror its PDF extraction semantics exactly when exporting hashes. Source bytes and full copyrighted extraction remain local and untracked. Test using synthetic local fixtures and never fetch historical witnesses in routine CI.

Commit metadata-only changes to `registry/catalog.json`; keep the content-addressed bytes under ignored `local/` or an explicitly chosen external store. Edition IDs and hashes are immutable. A local byte match does not establish remote source identity, legal rights, interpretation fidelity, or proof validity.

Use Rust for implementation. Reuse existing repositories only where their crates provide a task-relevant primitive; `rust-kernels` currently has search/collection algorithms but no PDF extraction or cryptographic hashing adapter. Avoid adding cross-repository dependencies solely for nominal reuse.

Before changing the handoff contract, inspect `formal-logos/docs/source-evidence.md` and `formal-logos/scripts/source_evidence.py` at a pinned revision. Prefer one narrow source adapter and focused regression tests over a new ingestion framework.
