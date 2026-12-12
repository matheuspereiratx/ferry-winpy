# Windows Python — Ferry boarding check

Matches passengers to their booking at the gangway. Written in Python, targeting Windows Python.

A quick capture at boarding, matched to the ticket photo, with a crew override for failures.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Going further

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

If the scores look strange, the SDK docs are the place to start.
