# Agent guidance

- Read the README and contribution guide before making changes.
- Keep changes focused; do not modify datasets, saved models, or secrets unless
  explicitly requested.
- The app's training action overwrites files in `models/`; avoid it unless
  those changes are intended.
- Add focused tests for behavior changes and run `python -m pytest tests/`
  when the `tests/` directory exists.
