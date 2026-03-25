# Setup Guide

This project is designed to run on local n8n.

## Requirements

Before importing the workflow, make sure you have:

- n8n installed locally
- a Google account for Google Sheets access
- a LinkedIn account connected through n8n
- a Gemini / LLM API credential configured in n8n
- a stable internet connection

## Step 1: Install and run n8n locally

Install n8n on your machine and start it locally.

Once running, open the n8n UI in your browser and log in.

## Step 2: Create the Google Sheet

Create a Google Sheet with these columns:

- `Date`
- `Topic`
- `Post`
- `Status`

You can name the sheet anything you want, but make sure the workflow points to the correct file and tab.

## Step 3: Import the sanitized workflow JSON

Import the public workflow JSON file from the `workflows/` folder into n8n.

After import, reconnect the required credentials manually.

## Step 4: Configure credentials

Set up or reconnect these credentials in n8n:

- Google Sheets
- LinkedIn
- Google Gemini / LLM

Also replace any placeholders in the workflow, such as:

- `YOUR_GOOGLE_SHEET_ID`
- `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID`
- `YOUR_LINKEDIN_CREDENTIAL_ID`
- `YOUR_LINKEDIN_PERSON_ID`
- `YOUR_GEMINI_CREDENTIAL_ID`

## Step 5: Test Workflow 1

Run the draft generation branch manually.

Check that:

- the RSS feed loads successfully
- the LLM generates a draft
- a new row is appended to Google Sheets
- the new row has `Status = Pending`

## Step 6: Review and approve a draft

Open the Google Sheet, review the generated content, and update the row status from `Pending` to `Approved`.

You can also edit the post text before publishing.

## Step 7: Test Workflow 2

Run the posting branch manually.

Check that:

- the workflow reads rows from Google Sheets
- only rows with `Status = Approved` continue
- the LinkedIn post is created successfully
- the row status changes from `Approved` to `Posted`

## Step 8: Activate schedule triggers

Once both branches work correctly, activate the schedule triggers.

## Important Local Runtime Note

Because this project runs on local n8n:

- your laptop must be on
- your laptop must not be asleep
- n8n must be running
- your credentials must remain valid

Otherwise, scheduled workflows will not run.
