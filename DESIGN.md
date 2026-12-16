# mejok design notes

These design notes explain why mejok keeps its organizer guard report sorted, small and free of runtime dependencies.

Goal: organizer guard for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Recurrence rules with time zones expand differently across DST changes, so this case is handled explicitly.
