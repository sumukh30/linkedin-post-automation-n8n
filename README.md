# AI-Assisted LinkedIn Post Automation with n8n

A local n8n workflow that discovers content from RSS feeds, uses an LLM to generate LinkedIn-style drafts, stores them in Google Sheets for review, and publishes approved posts to LinkedIn.

## Overview

This project was built to reduce the time spent manually drafting LinkedIn posts while still keeping a human review step before publishing.

The workflow is split into two automation paths:

1. Content creation
   - Pulls an article from an RSS feed
   - Uses an LLM to turn it into a LinkedIn-ready draft
   - Stores the result in Google Sheets with a `Pending` status

2. Content posting
   - Reads rows from Google Sheets
   - Checks whether a row is marked `Approved`
   - Publishes the post to LinkedIn
   - Updates the row status to `Posted`

This setup makes the process faster without fully automating away the review step.

## Features

- RSS-based content discovery
- LLM-generated LinkedIn post drafts
- Google Sheets as a lightweight review queue
- Status-driven workflow: `Pending -> Approved -> Posted`
- Separate creation and posting flows
- Local n8n setup for full control and low cost

## Tech Stack

- n8n
- RSS Feed Read
- Google Gemini / LLM
- Google Sheets
- LinkedIn API
- Local n8n runtime

## Workflow Design

### Workflow 1: Draft Generation

Flow:
`Schedule Trigger -> RSS Read -> Limit -> Basic LLM Chain -> Append Row in Google Sheet`

Purpose:

- Fetch one article from the selected RSS feed
- Generate a natural LinkedIn-style post draft
- Save the draft in Google Sheets for review

### Workflow 2: Approval and Posting

Flow:
`Schedule Trigger -> Get Rows from Google Sheet -> If Status = Approved -> Create LinkedIn Post -> Update Row in Sheet`

Purpose:

- Check the Google Sheet for approved drafts
- Publish approved content to LinkedIn
- Mark the row as `Posted` after publishing

## Google Sheet Schema

The workflow uses a simple Google Sheet with these columns:

- `Date`
- `Topic`
- `Post`
- `Status`

### Status values

- `Pending` — draft created, waiting for review
- `Approved` — ready to publish
- `Posted` — already published to LinkedIn

## Repository Structure

```text
.
├── README.md
├── workflows/
│   └── linkedin-ai-auto-poster-sanitized.json
├── images/
│   └── workflow-overview.png
└── docs/
    └── setup.md
```

## Workflow Screenshot

![Workflow Overview](images/workflow-overview.png)

## Local Setup

This project is designed to run on local n8n.

### Requirements

- n8n installed locally
- Google Sheets credential configured in n8n
- LinkedIn credential configured in n8n
- Gemini / LLM credential configured in n8n
- Internet connection available when the workflow runs

### Important note for local scheduling

Because this project runs locally:

- your laptop must be on
- your laptop must not be asleep
- n8n must be running
- your credentials must still be valid

If any of these are not true, scheduled executions will not run.

## How to Use

1. Import the sanitized workflow JSON into n8n.
2. Reconnect or recreate your credentials inside n8n.
3. Replace placeholder values such as:
   - `YOUR_GOOGLE_SHEET_ID`
   - `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID`
   - `YOUR_LINKEDIN_CREDENTIAL_ID`
   - `YOUR_LINKEDIN_PERSON_ID`
   - `YOUR_GEMINI_CREDENTIAL_ID`
4. Create a Google Sheet with the required columns:
   - `Date`
   - `Topic`
   - `Post`
   - `Status`
5. Test Workflow 1 manually to confirm drafts are added to Google Sheets.
6. Change a row’s status from `Pending` to `Approved`.
7. Test Workflow 2 manually to confirm the post is published and updated to `Posted`.
8. Activate the schedule triggers.

## Security Note

This repository is meant to be public-friendly.

It does **not** include:

- API keys
- OAuth secrets
- tokens
- private credentials
- private sheet IDs
- personal account identifiers

If you recreate this project, use your own credentials and configuration values.

## Why this project

I built this project to learn how to connect content discovery, LLM prompting, spreadsheet-based approval logic, and API-driven publishing into one practical workflow.

It is a simple example of how automation can save time while still keeping human control over what gets published.

## Future Improvements

- Add multiple RSS sources and merge results
- Add email or Telegram approval notifications
- Add logging or analytics for posted content
- Support images or carousels
- Move to a VPS or cloud deployment for always-on execution
- Add retry/error handling

## Notes

The workflow JSON included in this repository is sanitized for public sharing. After import, you must reconnect credentials and replace placeholders with your own values.

## Documentation

Additional project notes are available in the `docs/` folder:

- `docs/google-sheet-schema.md`
- `docs/setup.md`
