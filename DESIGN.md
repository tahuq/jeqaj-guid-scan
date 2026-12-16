# jeqaj-guid-scan design notes

These design notes explain why jeqaj-guid-scan keeps its guid scan report sorted, small and free of runtime dependencies.

Goal: guid scan for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- UUID version 7 is time-ordered, version 4 is random, so this case is handled explicitly.
