# Server

Ordering chatbot, a small JSON-lines order store, confirmation and password-reset emails. It uses Python's standard library HTTP server; its dependencies are `nltk` and `anthropic`. Chat messages are interpreted by Claude (`claude-haiku-5-5`) when `ANTHROPIC_API_KEY` is set; otherwise, or if the call fails, the keyword rules answer. The chatbot was adapted from the `rule_based_chatbot` restaurant project; see `CHATBOT_CHANGES.md` for what changed and `API.md` for the endpoints.

Settings come from environment variables. Locally, `app.py` reads them from `server/.env` at startup (gitignored; variables already set, e.g. on Railway, win): `ANTHROPIC_API_KEY`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM`. See the root README for a template.

## Run

```bash
cd server
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python src/app.py          # http://127.0.0.1:8010

# optional: override port (example keeps old 8000 behavior)
SANDWICH_API_PORT=8000 .venv/bin/python src/app.py
```

Optional: install WordNet so the chatbot can match word forms (e.g. "tomatoes" → "tomato"). It still works without it, using the aliases in the menu.

```bash
.venv/bin/python -c "import nltk; nltk.download('wordnet', download_dir='.venv/nltk_data')"
NLTK_DATA=.venv/nltk_data .venv/bin/python src/app.py
```

## Test

```bash
.venv/bin/python -m unittest discover tests
```

## Layout

```
src/
├── app.py                  HTTP server, route table, loads server/.env
├── chatbot.py              intent detection and order conversation flow
├── message_interpreter.py  asks Claude what a chat message means
├── mailer.py               SMTP: order confirmation and reset-code emails
├── text_normalization.py   lemmatization (nltk WordNet)
├── routes/                 chat, menu, orders, auth (password reset codes) handlers
├── models/order_session.py in-memory order state per chat session
├── db/order_store.py       saves confirmed orders to db/data/orders.jsonl
└── learning_resource/
    ├── response_database.py          keywords, ingredient catalog, shop info
    ├── response_database_minimal.py  baseline copy used to undo learned keywords
    ├── model_learning.py             learns unknown words, guesses intents
    └── training_sentences.txt        generated order sentences for model_learning.py
dev/
├── generate_training_sentences.py   writes training_sentences.txt
└── test_chat.html                   standalone page for trying the chat API
```

Runtime files, not committed: `src/db/data/orders.jsonl`, `src/learning_resource/learned_interactions.jsonl`, `src/learning_resource/learning_log.txt`.

The learning layer can add learned keywords directly into `response_database.py`. To undo them, copy `response_database_minimal.py` over `response_database.py`.
