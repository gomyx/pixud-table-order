# pixud-table-order design notes

These design notes explain why pixud-table-order keeps its table order report sorted, small and free of runtime dependencies.

Covers table order for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Dotted keys and table headers can define the same table in conflicting ways, so this case is handled explicitly.
