# n8n Test Orders Workflow

A simple n8n workflow that receives an order as JSON via a webhook, writes it to a Google Sheet, and logs any failure to an `Error_Log` tab.

## Architecture

```
POST /webhook/test-orders
        |
     Webhook
        |
 Write Order to Sheet (Orders tab)
     |success            |error
 Respond 200        Log Error to Sheet (Error_Log tab)
                          |
                    Respond 500
```

## Prerequisites

- Node.js (check the n8n docs for the currently supported version) and npm
- Git and a GitHub account
- A Google account

## Setup steps

### 1. Create the GitHub repo

```bash
mkdir n8n-test-orders && cd n8n-test-orders
git init
# create the repo on github.com (or: gh repo create n8n-test-orders --public --source=. --remote=origin)
git remote add origin https://github.com/<your-username>/n8n-test-orders.git
```

### 2. Run n8n locally

```bash
npx n8n
```

Open http://localhost:5678 and create the owner account on first run.

### 3. Create the Google Sheet

Create a sheet named `Test Orders` with two tabs:

**Orders** (row 1 headers):

| order_id | customer_name | product | quantity | price | received_at |
|---|---|---|---|---|---|

**Error_Log** (row 1 headers):

| timestamp | error | payload |
|---|---|---|

Copy the Sheet ID from the URL: `https://docs.google.com/spreadsheets/d/<SHEET_ID>/edit`.

### 4. Connect Google Sheets credentials in n8n

1. In n8n: Credentials > Create > **Google Sheets OAuth2 API**.
2. Follow n8n's on-screen guide (create an OAuth client in Google Cloud Console, enable the Google Sheets API and Google Drive API, add `http://localhost:5678/rest/oauth2-credential/callback` as the redirect URI).
3. Click "Sign in with Google" and save.

### 5. Import the workflow

1. Workflows > Import from File > select `workflow.json`.
2. In both Google Sheets nodes: select your credential and paste your Sheet ID.
3. Save.

### 6. Test it

Click "Listen for test event" on the Webhook node, then:

```bash
curl -X POST http://localhost:5678/webhook-test/test-orders \
  -H "Content-Type: application/json" \
  -d '{"order_id":"1001","customer_name":"Ali Khan","product":"Notebook","quantity":2,"price":450}'
```

Expected: `{"status":"ok","order_id":"1001"}` and a new row in the `Orders` tab.

For the production URL, toggle the workflow to **Active** and use `/webhook/test-orders` instead of `/webhook-test/test-orders`.

### 7. Test the failure path

Temporarily rename the `Orders` tab (or change the Sheet ID to an invalid one), send the same request again.
Expected: HTTP 500 response and a new row in `Error_Log` with the timestamp, error message and payload. Restore the tab name afterwards.

### 8. Export the workflow

In n8n: workflow menu (three dots) > Download. Save as `workflow.json` in this repo (remove any credential IDs/secrets if present; the export only contains credential names/IDs, not secrets).

## How error routing works

The "Write Order to Sheet" node has **On Error = Continue (using error output)**. Success items go to the first output, failed items to the second, which appends a row to `Error_Log` and returns HTTP 500.

## Files

- `workflow.json` - exported n8n workflow
- `README.md` - this document

## Troubleshooting

- 404 on webhook: use `/webhook-test/` only while "Listen for test event" is active; otherwise activate the workflow and use `/webhook/`.
- Google auth error: confirm the redirect URI and that the Sheets/Drive APIs are enabled.
- Columns empty: the payload must be sent as JSON with `Content-Type: application/json`, and the field names must match the expressions in the node.
