# email-guard

A small Flask web app for checking an email template before sending. Paste a header/body template, expand its placeholder tags into a concrete message, and run it through a local SpamAssassin installation to see the score and the rules that triggered.

## What it does

- Expands placeholder/random tags in the template (for example `{{random}}`-style tags handled by the built-in `TagEngine` in `app.py`) so the message can be scanned as a recipient's filter would see it.
- Rebuilds the header and body into a `multipart/alternative` message with a generated plain-text part (`build_fixed_template`).
- Runs `spamassassin -t` on the result and parses the score, threshold and triggered rule names/descriptions.
- Reports a simple status based on the score: SAFE, ATTENTION or BLOCKED.
- Serves a single-page UI from `templates/index.html` via the `/` and `/scan` routes.

## Run

Requires Python, Flask (see `requirements.txt`) and SpamAssassin available on the PATH.

```bash
pip install -r requirements.txt
python app.py
```

The app listens on port 5000. A `Dockerfile` is included for containerised runs.

## Notes

Internal operations utility, built to solve a real deliverability workflow problem. It scans templates locally; it does not send mail.
