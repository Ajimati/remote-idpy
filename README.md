# A ID reader Python take on remote worker clock-in

Clocks a remote worker in with a live face check. Written in Python, targeting ID reader Python.

The worker captures from their laptop; liveness plus a match decides whether the punch counts.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Going further

If you'd rather not wire each step up by hand, FaceOnLive's [idv-agent](https://github.com/faceonlive/idv-agent) packages ID + face + liveness into one flow.

Small PRs welcome. Nothing here is set in stone.
