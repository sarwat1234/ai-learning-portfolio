# Online Store Support Chatbot

A learning project: an AI assistant that answers questions using a fictional store's policies.

## What it does

- Answers policy questions using `store-policies.md`.
- Uses earlier messages to understand follow-up questions.
- Clears conversation history with **Start a new conversation**.
- Displays the policy document under **View store policies**.
- Acknowledges missing information rather than inventing policies.
- Explains that it cannot issue refunds or access customer accounts.
- Shows useful messages for API authentication, credit, and connection problems.

## How it works

The Streamlit interface accepts a message. Python sends that message, the earlier conversation, and the store policies to the OpenAI Responses API using `gpt-6-luna`. The app displays the reply and keeps successful turns in Streamlit session state.

The entire small policy file is sent with each request. This version does not search a collection of documents. Conversation history is not saved permanently.

## Files

| File | Purpose |
| --- | --- |
| `app.py` | Interface, conversation history, instructions, and API calls |
| `store-policies.md` | Editable fictional store information |
| `requirements.txt` | Direct Python dependencies and their current versions |
| `.streamlit/secrets.toml` | Local API key; excluded from Git by the portfolio's `.gitignore` |

## Run locally

Use Python 3.13. From this project folder, create an environment on a new setup:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

For the existing setup, just activate the existing environment.

Create `.streamlit/secrets.toml` locally and replace the placeholder with your own key:

```toml
OPENAI_API_KEY = "your-api-key-here"
```

Keep this file private. The API account needs available credits or billing access. Sending messages may incur API charges.

Start the app:

```bash
python -m streamlit run app.py
```

Open the local address printed in the terminal. After editing policies, save the file and rerun or refresh the app; start a new conversation when checking changed policies.

## Checks completed during learning

The learner confirmed working AI replies, follow-up context, conversation reset, policy answers, missing-policy handling, resistance to a request to override the return window, and honest handling of a request to issue a refund. The learner also confirmed that adding support hours to the policy file changes answers and that the policy viewer displays correctly.

These checks cover the examples tried; they do not guarantee every future model answer will be correct.

## What I learned

Python environments and packages, Streamlit inputs and displays, private API key storage, API requests, conversation history, model instructions, supplying business information from a file, and checking model behavior.
