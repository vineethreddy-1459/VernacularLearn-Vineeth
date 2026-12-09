# Team package — Vineeth — Translation

This ZIP contains the complete runnable VernacularLearn integration baseline so the team can launch and test its work without waiting for other packages.

## Primary ownership
- `modules/translation.py`

## Shared module contracts
- `render_home()`
- `render_dashboard(user)`
- `render_translation()`
- `render_assistant()`
- `render_practice(user)`
- Shared database and Gemini services live in `core/`.

Please coordinate edits to shared files through Git branches and pull requests. Do not commit `.env` or database files.
