# vunir design notes

These design notes explain why vunir keeps its unc scan report sorted, small and free of runtime dependencies.

Goal: unc scan for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Path length limits differ between systems and APIs, so this case is handled explicitly.
