# Stock CLI — Project Conventions

- Use type hints on all function signatures
- Format all monetary values as $X,XXX.XX (with comma separators)
- Use Rich tables for any tabular CLI output
- Error messages should be user-friendly — no raw stack traces
- All CLI commands must have descriptive --help text
- Use logging module for debug output, never print() for debugging
