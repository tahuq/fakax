# gilub design notes

These design notes explain why gilub keeps its zip64 fix report sorted, small and free of runtime dependencies.

Goal: zip64 fix for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set, so this case is handled explicitly.
