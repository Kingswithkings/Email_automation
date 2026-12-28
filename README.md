# Email_automation: Warehouse Department Email Routing

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25729377.svg)](https://doi.org/10.5281/zenodo.25729377)

Email_automation reads a shared business mailbox (Microsoft 365 or Zoho Mail). It assigns each new message to one of twelve departments and gives it a priority, then forwards an annotated copy to that department's mailbox. It was built for a small warehouse and distribution business whose suppliers, carriers, customers and staff all write to one inbox.

A technical report covers the design, the evaluation and the known limitations in detail: *Hybrid Rule and LLM Triage of Operational Email* (Idogu, 2026), <https://doi.org/10.5281/zenodo.25729377>. It evaluates commit [`96da8a6`](https://github.com/Kingswithkings/Email_automation/tree/96da8a6ddbdcaa44dca8de4378d6111f3aa4c53f).

## How it works

```
mailbox ──list──▶ process_mailbox_messages ──classify──▶ rule tier ──(low confidence)──▶ LLM tier
   ▲                    │                                                                    │
   └──── forward ◀──────┴── record message ID in SQLite ledger (only after a successful send) ◀┘
```

- **Provider adapter** (`app/services/mail.py`). Dispatches to Microsoft Graph (`graph.py`) or Zoho Mail (`zoho.py`). Zoho messages are converted to the Graph message shape, so the routing logic does not depend on the provider.
- **OAuth 2.0** (`app/routes/auth.py`). Uses the authorisation-code flow with a `state` check. Tokens are kept on the server, and refresh tokens are renewed 120 s before they expire.
- **Classification cascade** (`app/main.py`):
  1. *Rule tier.* Keyword scoring over 11 departments, with a score of 3 or more giving high confidence and 2 giving medium. It returns the keywords it matched and a score.
  2. *LLM tier.* Used only when the rule tier's confidence is low. It calls `gpt-4o-mini` at temperature 0 and checks the output against the fixed lists of departments and priorities.
- **De-duplication ledger.** A SQLite table `processed_mailbox_messages` with a unique `message_id`.
- **Background worker.** Polls every authenticated mailbox every `AUTO_ROUTE_INTERVAL_SECONDS`.
- **Dashboard** (`app/dashboard.py`). A Streamlit console for test messages, manual runs and logs.

Departments map to four destination addresses, set in `DEPARTMENT_EMAILS` in `app/main.py`. Edit these for your own organisation.

Each forwarded message has a subject such as `[OPERATIONS | HIGH] Urgent dispatch for ORD1001`. Its body is an audit block giving the department, confidence, method, reason, priority and the keywords that matched.

## Requirements

- Python 3.11 or newer (evaluated on 3.13)
- An Azure app registration (Microsoft Graph delegated permissions `User.Read`, `Mail.Read`, `Mail.Send`, `offline_access`) **or** a Zoho API console client (`ZohoMail.accounts.READ`, `ZohoMail.folders.READ`, `ZohoMail.messages.ALL`)
- An OpenAI API key (required at start-up, see Known limitations)

## Setup

```bash
git clone https://github.com/Kingswithkings/Email_automation.git
cd Email_automation
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # then fill in the values
```

Set the redirect URI in your Azure or Zoho app registration to `http://localhost:8000/auth/callback`, so that it matches `AZURE_REDIRECT_URI` or `ZOHO_REDIRECT_URI`.

## Running

Run these from the repository root, because the SQLite database and the token cache are created in the current directory:

```bash
uvicorn app.main:app --reload             # API on http://localhost:8000
streamlit run app/dashboard.py            # dashboard on http://localhost:8501
```

Then sign in to the mailbox once in a browser:

- Microsoft: `http://localhost:8000/auth/login?provider=microsoft`
- Zoho: `http://localhost:8000/auth/login?provider=zoho`

After sign-in, the background worker routes new mail automatically. If `AUTO_ROUTE_ENABLED=true`, it does so every `AUTO_ROUTE_INTERVAL_SECONDS`, with a minimum of 15 s.

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/auth/login?provider=` | Start the OAuth flow |
| GET | `/auth/callback` | OAuth redirect target |
| GET | `/auth/token-status`, `/auth/logout` | Inspect or revoke the session token |
| GET | `/me`, `/emails` | Profile and newest messages |
| POST | `/process-email` | Classify a supplied `{sender, subject, body}` without touching the mailbox |
| POST | `/auto-route-emails` | Run the mailbox pipeline once |
| GET | `/processed-emails`, `/automation-logs` | In-memory logs |
| POST | `/send-test-email` | Send a fixed test message |
| GET | `/debug-session`, `/debug-token` | Development diagnostics only |

## Known limitations

These come from the evaluation in the technical report and have not yet been fixed:

1. **Self-forwarding on Microsoft Graph.** `/me/messages` lists every folder, including Sent Items, so the service can pick up and re-forward its own forwards. Until this is fixed, list `mailFolders/inbox/messages` instead, or skip mail sent from the mailbox's own address.
2. **Duplicate forwards under concurrency.** If a manual run of `/auto-route-emails` overlaps with the poller, every new message is forwarded twice.
3. **Fixed 10-message window.** Each cycle reads only the newest 10 messages, so messages are lost when more than 10 arrive between polls.
4. **Rule-tier confidence.** The fixed bonus for words such as "order" makes single-word matches count as *high* confidence.
5. **LLM output parsing.** The response must be bare JSON. A fenced or prefixed response falls back to `general`.
6. **Development defaults.** These include the `dev-secret` session key, non-HTTPS cookies, a plaintext `token_cache.json` and the debug endpoints. Change all of them before deploying anywhere other than localhost.
7. **Data protection.** Messages that the rule tier cannot classify confidently are sent to OpenAI. Check your data-processing obligations, especially for HR mail.

## Citation

If you use this work, please cite the technical report:

> Idogu, K. U. (2026). *Hybrid Rule and LLM Triage of Operational Email: Design, Failure Analysis and Evaluation of a Multi-Provider Department-Routing Service for Warehouse Operations* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25729377

Citation metadata is in [`CITATION.cff`](CITATION.cff).

## Licence

[MIT](LICENSE) © 2026 Kings Uthana Idogu
