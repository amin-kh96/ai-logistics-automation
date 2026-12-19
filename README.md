# AI-Driven B2B Lead Generation & Outreach (n8n)

An end-to-end n8n workflow that **finds** logistics companies, **enriches** them with a contact email, **logs** them in Google Sheets, and **sends** a personalized business proposal written by Google Gemini. It was built for the Logistics & Supply Chain sector in Genoa, Northern Italy.

![Workflow in the n8n editor](Screenshot%20%28185%29.png)

## How it works

```mermaid
flowchart LR
    A[Manual trigger] --> B[Google Places<br/>Text Search<br/>'Logistica a Genova']
    B --> C[Split results]
    C --> D[Place Details<br/>get website]
    D --> E{Has website?}
    E -- yes --> F[Hunter.io<br/>domain email lookup]
    F --> G[Google Sheets<br/>append lead<br/>Status: Ready to Send]
    G --> H[Loop over leads]
    H --> I[Gemini 2.5 Flash<br/>write formal Italian email]
    I --> J[SMTP send<br/>HTML + signature]
    J --> K[Wait 1 min]
    K --> H
```

1. **Discovery:** queries the Google Places Text Search API for logistics companies in Genoa.
2. **Website lookup:** calls Place Details for each result and keeps only companies that list a website.
3. **Enrichment:** extracts the domain from the website and uses Hunter.io to find a public company email.
4. **CRM logging:** appends each lead (company, email, industry, city) to Google Sheets with status `Ready to Send`.
5. **Personalized copy:** for each lead, Gemini 2.5 Flash writes a formal Italian cold email (using *Lei*) in the voice of an AI consultant for the logistics sector, tailored to the company name.
6. **Delivery:** sends the email as HTML with a branded signature through an SMTP server.
7. **Throttling:** waits one minute between sends to stay within API and mail-server limits and reduce spam flagging.

## Tech stack

| Layer | Tool |
|---|---|
| Orchestration | n8n |
| Lead discovery | Google Places API (Text Search + Place Details) |
| Contact enrichment | Hunter.io |
| LLM | Google Gemini 2.5 Flash (n8n LangChain node) |
| CRM / storage | Google Sheets |
| Email | SMTP |

## Setup

1. Import `workflow.json` into n8n (**Workflows → Import from file**).
2. Add your own credentials in n8n for Google Sheets, Google Gemini, Hunter.io and SMTP.
3. Replace the placeholders in the workflow:
   - `REPLACED_WITH_YOUR_SECURE_API_KEY` in both HTTP Request nodes (Google Places API key)
   - `YOUR_SPREADSHEET_ID_HERE` in the Google Sheets node
   - the sender address in the **Send email** node
4. Create a sheet with the columns `CompanyName`, `Email`, `Industry`, `City`, `Status`.
5. Change the search query (`Logistica a Genova`) to target another sector or city.

No API keys or credentials are included in this repository.

## Compliance

This workflow sends unsolicited B2B email, which in the EU falls under GDPR and national e-privacy rules. If you run it:

- contact only generic company addresses published for business enquiries, not personal addresses of individuals;
- identify yourself clearly and include an easy opt-out in every email;
- record opt-outs in the sheet and exclude those leads from future runs;
- keep sending volumes low (the built-in delay helps) and check the rules that apply in your country.

## Possible improvements

- Feed the company's website content into the Gemini prompt for deeper personalization.
- Add an opt-out column and skip leads that have unsubscribed.
- Deduplicate leads already present in the sheet before sending.
- Replace the manual trigger with a schedule.

---
**Amin Khakpour** · [LinkedIn](https://www.linkedin.com/in/aminkhakpour/) · [Email](mailto:amin.khakpour@simulationteam.com)
