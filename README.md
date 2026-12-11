# Wallet face login, ID reader Python version

Signs a user into a mobile wallet with a live face check. I put this together in Python for ID reader Python.

Used for login and small payments. Big transfers ask for a second check.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

I tested this on a couple of devices only. Your results may differ.
