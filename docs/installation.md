# Installation

← [Back to README](../README.md)

## Requirements

- n8n (tested on Community Edition 3.5.6, self-hosted with Docker)
- A Gmail account that receives the website form notifications (the trigger filters `from:netlify diagnostico`; change the query for another form)
- A Google Sheet used as the CRM
- An Anthropic API key
- A Telegram bot and the chat ID it should write to

## Run n8n locally (Docker)

A minimal example. The important part is binding the port to localhost only, so the editor is not exposed to your network:

```bash
docker volume create n8n_data
docker run -d --name n8n --restart unless-stopped \
  -p 127.0.0.1:5678:5678 \
  -e GENERIC_TIMEZONE=Europe/Madrid -e TZ=Europe/Madrid \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Open `http://localhost:5678` and create the owner account.

## Set up the workflows

1. **Import the error handler first:** *Create workflow* → `⋯` → *Import from file* → `workflows/AOS-00-SYS-01_gestor-de-errores.json`. Put your chat ID in its Telegram node and publish it.
2. Import `AOS-01-LEAD-01_recepcion-y-registro.json` and `AOS-01-LEAD-04_seguimiento-24h.json` the same way.
3. **Create your own credentials** in n8n (Gmail OAuth2, Google Sheets OAuth2, Anthropic API, Telegram) and select them in every node marked in red. Credentials live only in n8n, never in the workflow files.
4. **Create the CRM:** a Google Sheet with two tabs, `Leads` and `Log`, whose header rows are [`kit/crm/crm-leads-columnas.csv`](../kit/crm/crm-leads-columnas.csv) and [`kit/crm/crm-log-columnas.csv`](../kit/crm/crm-log-columnas.csv).
5. **Fill in the `Config cliente` node** in LEAD-01 and LEAD-04: replace `TU_ID_DE_HOJA_DE_GOOGLE` (your Google Sheet ID), `TU_TELEGRAM_CHAT_ID` (your Telegram chat ID), `correo@tuempresa.com` (your email), the business name and the signature.
6. **Adapt it to the business:** sectors and points in `Puntuar` (see [`kit/reglas-puntuacion.json`](../kit/reglas-puntuacion.json)), prompts in `Preparar petición IA` and `Preparar borrador IA` (see [`kit/prompts/`](../kit/prompts/)), and the text of `Enviar acuse`.
7. In LEAD-01 and LEAD-04: `⋯` → *Settings* → **Error Workflow** = the error handler.

## Test before going live

1. **Disable** the `Enviar acuse` and `Crear borrador` nodes, so no real email is sent.
2. Run the main workflow from the **Manual Trigger** (the exam branch).
3. Open the output of `Corregir examen`: overall score, score per field, and every failure listed as *expected vs. got*.
4. Pass criteria: spam and sector correct on every case, need correct in at least 13/15, no invalid JSON. If it fails, adjust the prompt and run it again.
5. Clear the test rows from the sheet, re-enable the two nodes and publish.
