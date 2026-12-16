# dahax design notes

These design notes explain why dahax keeps its array values report sorted, small and free of runtime dependencies.

Goal: array values for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- There is no INI standard; every parser picks its own comment and escape rules, so this case is handled explicitly.
