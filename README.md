# Badge face login, ID reader Python version

Here is a ID reader Python project in Python that handles this case. Opens coworking doors and desks with a face instead of a badge.

Members enrol once. The door reader sends a capture and gets back a member id or nothing.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Quick start

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Fixes and questions are welcome. Open an issue if something breaks.
