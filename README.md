# CaptainPDF MCP server

CaptainPDF is a PDF editor for macOS. Its built-in MCP server lets Claude, ChatGPT, Cursor and other MCP apps read, edit, fill, sign, redact, share and send PDFs on your Mac.

The server is part of the CaptainPDF app. There is nothing else to install, and this repository holds documentation only.

- Website and download: https://pdf.captainfile.com
- Help (AI apps / MCP): https://pdf.captainfile.com/help

## Requirements

- macOS 15 Sequoia or later
- CaptainPDF installed in `/Applications` (download the .dmg from https://pdf.captainfile.com, open it and drag CaptainPDF to Applications)

## Connect an AI app

### The easy way

1. Open CaptainPDF › Settings › AI apps.
2. Turn on **Let AI apps use CaptainPDF**.
3. Click **Connect** next to your app (Claude, Cursor…).
4. Quit and reopen the AI app, then ask: "Summarize the PDF I have open in CaptainPDF."

### One-click bundle (.mcpb)

Download [captainpdf-0.2.5.mcpb](https://github.com/Fleetiqo/captainpdf-mcp/releases/download/v0.2.5/captainpdf-0.2.5.mcpb) and open it with an app that installs MCP bundles, such as Claude for macOS. The bundle holds only a manifest and a small launcher (see [`bundle/`](bundle/)) that starts the MCP server built into CaptainPDF, so CaptainPDF must be installed and **Let AI apps use CaptainPDF** turned on.

### By hand

The server runs over stdio. Add this entry to your MCP app's configuration (this is what the Connect button writes for Claude and Cursor):

```json
{
  "mcpServers": {
    "captainpdf": {
      "command": "/Applications/CaptainPDF.app/Contents/MacOS/CaptainPDF",
      "args": ["--mcp"]
    }
  }
}
```

Claude Code, in Terminal:

```sh
claude mcp add --scope user captainpdf -- "/Applications/CaptainPDF.app/Contents/MacOS/CaptainPDF" --mcp
```

## What AI apps can reach

- The PDFs open in CaptainPDF, and the Desktop, Documents, Downloads and iCloud Drive folders. You can add other folders in Settings › AI apps.
- Tools that send, delete, publish or sign something ask you first in CaptainPDF.

## Tools (37)

**Open and read**

| Tool | What it does |
|---|---|
| `list_open_documents` | The PDFs open in CaptainPDF right now, with their paths and page counts. |
| `open_document` | Opens a PDF in a CaptainPDF window so you can see it. |
| `get_document_info` | Pages, page size, title, author, file size, and whether it has form fields, text, a password or signatures. |
| `read_text` | The text of a PDF, page by page. |
| `search_text` | Finds a word or phrase (case-insensitive), with each match's page and line. |
| `get_page_image` | A picture of one page (PNG), to check its layout, signatures or pictures. |

**Edit text**

| Tool | What it does |
|---|---|
| `read_paragraphs` | The paragraphs of one page as the text editor sees them, each with an id for `edit_paragraphs`. |
| `edit_paragraphs` | Rewrites paragraphs in place, in their own font, size and colour. The text stays real, searchable text. |
| `replace_text` | Replaces every occurrence of a word or phrase, in its own font (a date, a name, an amount…). |
| `add_text` | Adds a paragraph of real text on a page. |
| `create_pdf` | Makes a new A4 or Letter PDF from Markdown. |

**Pages**

| Tool | What it does |
|---|---|
| `merge_pdfs` | Joins several PDFs into one, in the order given. |
| `extract_pages` | Makes a new PDF with only some pages. |
| `delete_pages` | Removes pages (asks first). |
| `rotate_pages` | Turns pages by 90, 180 or 270 degrees. |
| `reorder_pages` | Puts the pages in a new order. |
| `insert_blank_page` | Adds a blank page of the same size after a page. |
| `add_page_numbers` | Writes page numbers (or Bates numbers) at the bottom of every page, as real text. |
| `compress_pdf` | Makes the PDF smaller by recompressing its pictures for screen use. |

**Forms and signing**

| Tool | What it does |
|---|---|
| `list_form_fields` | The fillable fields of a form: name, type, current value, choices. |
| `fill_form` | Fills form fields by name. |
| `fill_from_my_details` | Fills empty name, email, phone, company, address and similar fields with the details saved in CaptainPDF. |
| `sign_document` | Places your saved signature (and today's date) on a page (asks first). |

**Privacy and security**

| Tool | What it does |
|---|---|
| `find_personal_details` | Counts the emails, phone numbers, card and bank numbers, and ID and tax numbers in a PDF, per page. |
| `redact` | True redaction: removes the text and drawings under black boxes from the file (asks first). |
| `protect_with_password` | Saves a copy that needs a password to open. |
| `unlock_pdf` | Saves a copy without the password, given the password. |
| `remove_metadata` | Removes the title, author, subject, keywords, creator and producer from a copy. |

**Send for signature** (needs a CaptainFile account)

| Tool | What it does |
|---|---|
| `request_signatures` | Sends a PDF to one or more people to sign in their browser, no account needed for them (asks first). |
| `list_signature_requests` | Your signature requests, with each signer's status. |
| `remind_signer` | Emails a reminder to whoever's turn it is (asks first). |
| `cancel_signature_request` | Cancels a request so its links stop working (asks first). |
| `download_signed` | Saves the signed PDF with its signing record once everyone has signed. |

**Share and email**

| Tool | What it does |
|---|---|
| `create_share_link` | Uploads the PDF to captainfile.com and returns a link, with optional password, expiry and view-only (asks first). |
| `list_share_links` | Your PDF links, with views, downloads and expiry. |
| `revoke_share_link` | Stops a link at once and deletes the PDF from captainfile.com (asks first). |
| `email_draft` | Opens a new email in Mail with the PDF attached, for you to check and send. It never sends anything itself. |

The server also offers three prompts: `contract_for_signature`, `clean_before_sending` and `fill_and_sign`.

## Example prompts

- "Summarize the PDF I have open in CaptainPDF and list every date and amount in it."
- "Redact all emails and phone numbers in ~/Downloads/lease.pdf, remove its metadata, then compress it so I can email it."
- "Fill this form with my details, sign it on the last page, and send it to anna@example.com for her signature."

## Support

Questions and help: https://pdf.captainfile.com/help
