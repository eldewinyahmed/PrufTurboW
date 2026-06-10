PruefTurbo Web Completed v2
===========================

Run on Windows:
1. Extract this folder.
2. Double-click run_local.bat
3. Open http://127.0.0.1:8000

Manual run:
  py -m venv .venv
  .venv\Scripts\activate
  pip install -r requirements.txt
  python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000

Completed features:
- Excel test specification upload
- Test case browser
- JSON/Excel dictionary upload
- Dictionary create/add/update/delete/export
- Direct CAPL generation
- Dictionary-based CAPL generation
- CAPL save/download/viewer
- Traceability Matrix endpoint and UI
- KPI Dashboard endpoint and UI
- Session-local state using browser cookie
- Persistent dictionary file under data/standard_dictionary.json

Notes:
- The original CAPL engine is preserved in app/pruefturbo_engine.py.
- Generated files are stored in outputs/.
- Uploaded files are stored in uploads/.
- For production/multi-user hosting, add authentication and a database-backed session store.
