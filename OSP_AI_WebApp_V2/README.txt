OSP AI Web App V2 (prototype)
Server: pip install -r requirements.txt
Set OPENAI_API_KEY in server environment; optionally OPENAI_MODEL.
Run python app.py for local testing, open http://127.0.0.1:5053
For hosted server use gunicorn app:app and configure authentication, HTTPS and access restrictions before sharing. Do not publish unauthenticated.
Upload Excel in browser (requires internet for SheetJS). Data stays in browser until selected job and related records are sent to AI via server. Obtain company approval before using real data. No persistent shared database or login in this prototype. AI output is advisory. API costs apply. No key included.
