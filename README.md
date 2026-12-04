# Student Form Submission Automation (n8n)

An n8n workflow that receives a student registration form, saves the student's details as a new row in a Google Sheet, and sends that student a welcome email.

## Workflow Overview

```
Webhook (POST /registration)
   ↓
Append row in sheet (Google Sheets)
   ↓
Send a message (Gmail)
```

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Webhook | Webhook (POST) | Receives the form submission at the path `registration` |
| 2 | Append row in sheet | Google Sheets (Append Row) | Saves the student's details as a new row |
| 3 | Send a message | Gmail (Send) | Sends a welcome email to the student |

## Expected Webhook Input

Send a JSON body with these keys:

```json
{
  "name": "Usman Tariq",
  "email": "usman.tariq@example.com",
  "phone": "+923118889900",
  "course": "Automation with n8n",
  "city": "Lahore",
  "preferred_batch": "Morning",
  "source": "Friend"
}
```

| Field | Description | Example |
|-------|-------------|---------|
| name | Student's full name | Usman Tariq |
| email | Student's email address (used for the welcome email) | usman.tariq@example.com |
| phone | Phone number, international format | +923118889900 |
| course | Course the student selected | Automation with n8n |
| city | Student's city | Lahore |
| preferred_batch | Morning, Evening, or Weekend | Morning |
| source | How the student found us | Friend |

All seven fields should be present in every request. Missing fields will be saved as empty cells in the sheet and may produce an incomplete email.

## Google Sheet Setup

1. Create a Google Sheet (the workflow was built with a sheet named `student form submission`, tab `Sheet1`).
2. Add these exact headers in row 1:

```
name | email | phone | course | city | preferred_batch | source
```

**Important:** The column mapping in the Google Sheets node matches the headers including the spaces in `name `, `phone `, and `course `. If you rename the headers, update the column mapping in the node so the names match exactly.

## Credentials Required

Credentials are not stored in the exported JSON. Create them in n8n before running the workflow:

- **Google Sheets OAuth2 API** (scope: Google Sheets)
- **Gmail OAuth2 API** (scope: Gmail send)

Both use the same Google Cloud project. Add your n8n callback URL as an authorized redirect URI in Google Cloud Console.

## Setup Instructions

1. In n8n, go to **Workflows → Import from File** and select `student-welcome-workflow.json`.
2. Open the **Google Sheets** node, select your credential, choose your spreadsheet, and select the sheet tab.
3. Open the **Gmail** node and select your Gmail credential.
4. Click **Execute step** on the Webhook node with the pinned test data to check the flow.
5. Activate the workflow using the toggle at the top right.
6. Use the **Production URL** from the Webhook node to send real submissions:

```
POST https://<your-n8n-instance>/webhook/registration
Content-Type: application/json
```

## Testing

Six test cases were used to verify the workflow. Each uses the same keys with different values:

| Test | Name | Course | City | Batch | Source |
|------|------|--------|------|-------|--------|
| 1 | Ali Khan | Web Development | Lahore | Morning | Facebook |
| 2 | Sara Ahmed | Automation with n8n | Karachi | Evening | Friend |
| 3 | Hamza Iqbal | Data Analysis | Islamabad | Weekend | Website |
| 4 | Ayesha Noor | Digital Marketing | Rawalpindi | Morning | Instagram |
| 5 | Bilal Raza | Web Development | Faisalabad | Evening | LinkedIn |
| 6 | Mariam Sheikh | Graphic Design | Multan | Weekend | Google Search |

Test emails use `example.com` addresses so no real person receives a welcome email during testing. To check the email itself, temporarily replace one address with your own.

## Known Notes

- The Gmail subject line is currently `Welcome to our Course,{{course}}.`. A space after the comma would make it read more naturally: `Welcome to our Course, {{course}}!`
- The workflow name in the export is `My workflow`. Rename it to something descriptive before importing.
- The Gmail node reads recipient and template values from the Webhook node (`$('Webhook')`), so the welcome email uses the original form data.

## Files

- `student-welcome-workflow.json`: exported n8n workflow
- `README.md`: this file
