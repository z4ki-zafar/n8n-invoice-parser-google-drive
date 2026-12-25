# AI Invoice Parser (n8n + Google Drive + Gemini)

Drop an invoice into a Google Drive folder and get clean data in Google Sheets, automatically. Invoices that look wrong are set aside and flagged by email.

![Workflow](docs/images/workflow.png)

## What it does

- Watches a Drive **Inbox** folder for new files (checks every minute)
- Reads **PDF and image** invoices with Google Gemini
- Validates the result and catches duplicates (same vendor + invoice number)
- Saves a row to Google Sheets and moves the file to **Processed**
- Moves unclear or duplicate invoices to **Needs Review** and sends a Gmail alert

## How it works

```mermaid
flowchart LR
    A[New file in Inbox] --> B{PDF?}
    B -- yes --> C[Gemini reads PDF]
    B -- no --> D[Gemini reads image]
    C --> E[Validate fields]
    D --> E
    E --> F{Valid?}
    F -- no --> H[Needs Review + email alert]
    F -- yes --> G{Duplicate?}
    G -- yes --> H
    G -- no --> I[Save row to Google Sheets]
    I --> J[Move to Processed]
```

## Results

| Google Sheet log | Review alert email |
|---|---|
| ![Sheet](docs/images/google-sheet.png) | ![Alert](docs/images/review-alert-email.png) |

## Setup (about 15 minutes)

1. **Google Drive:** create a folder with three subfolders: `Inbox`, `Processed` and `Needs Review`.
2. **Google Sheets:** create a sheet whose first tab is named `Invoices`, with this header row:
   `Processed_At, Status, Vendor_Name, Invoice_Number, Invoice_Date, Due_Date, Currency, Subtotal, Tax, Total_Amount, File_Link`
3. **n8n credentials:** add Google Drive OAuth2, Google Sheets OAuth2, Gmail OAuth2 and a Google Gemini API key.
4. **Import** `workflow/invoice-parser-google-drive.json` (Workflows, then Import from file).
5. **Replace the placeholders** and assign your credentials:

   | Node | Set this |
   |---|---|
   | Google Drive Trigger | `Inbox` folder ID |
   | Move to Processed | `Processed` folder ID |
   | Move to Needs Review | `Needs Review` folder ID |
   | Check Duplicate, Save Invoice | your Google Sheet ID |
   | Review Alert | your email address |

   A folder or sheet ID is the long text at the end of its Google URL.
6. **Activate** the workflow and drop a test invoice into `Inbox`.

## When an invoice goes to Needs Review

- Gemini cannot read it, or it does not look like an invoice
- `vendor_name`, `invoice_number`, `invoice_date` or `total_amount` is missing
- `total_amount` is not a positive number
- `invoice_date` is not a valid `YYYY-MM-DD` date
- The same vendor and invoice number are already in the sheet

## Limitations

- Supports PDF and image files only
- AI can misread blurry scans, so review important invoices
- Line items are extracted but not saved to the sheet yet
- There is no global error workflow yet (if an API call fails, the run stops)
- Duplicates are matched on vendor + invoice number only
- Built and tested with sample invoices. Test with your own documents before relying on it.

## Tech stack

n8n, Google Drive, Google Sheets, Gmail, Google Gemini API

## Author

**Zaki Zafar** ([@z4ki-zafar](https://github.com/z4ki-zafar)). I build n8n automations. Need something similar? [Fiverr](https://www.fiverr.com/mhammadzaki)

- **Hire me on Fiverr:** [Check out my gig](https://www.fiverr.com/s/RVBYYEN)

## License

MIT
