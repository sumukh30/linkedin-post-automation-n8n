# Google Sheet Schema

This project uses Google Sheets as a lightweight review and publishing queue.

## Columns

- `Date` — timestamp used as the row key
- `Topic` — article or content title from the RSS feed
- `Post` — generated LinkedIn post text
- `Status` — publishing state of the row

## Status Values

- `Pending` — draft created and waiting for review
- `Approved` — reviewed and ready to publish
- `Posted` — already published to LinkedIn

## Workflow Logic

- Workflow 1 appends a new row with `Pending`
- You manually review and edit the content in Google Sheets
- You change `Status` from `Pending` to `Approved`
- Workflow 2 reads approved rows, publishes them to LinkedIn, and updates the row to `Posted`

## Notes

- `Date` is used as the matching key when updating rows
- The sheet acts as a simple approval system between generation and publishing
