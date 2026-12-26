# EZ Invoicing for AI assistants

Prepare UAE e-invoices and credit notes in plain words, check them against the UAE rules (PINT AE), send them over Peppol and see their status.

This repository only points your assistant to the EZ Invoicing server, `https://app.ez-invoicing.com/mcp`. It runs no code on your computer.

## Before you start

You need an EZ Invoicing account: https://app.ez-invoicing.com. Live Peppol delivery is being activated. Until it is on for your company, sending works in test mode and no buyer receives the invoice.

## Install

- **Cursor / Grok Build and other assistants:** add a custom MCP server with the address above. Guides: https://ez-invoicing.com/ai-assistants/
- **Gemini CLI:** `gemini extensions install https://github.com/Malyshev2222/ez-invoicing-connector`, then `/mcp auth ez-invoicing`

The assistant opens the EZ Invoicing sign-in. You choose the companies and one of three levels: only look, prepare drafts, or prepare and send. You can change the level or disconnect under Integrations.

## Try

- Which of my invoices are not delivered yet?
- Prepare an invoice to Gulf Trading LLC for 10 hours of consulting at 450 AED plus VAT. Do not send it.
- Prepare a credit note for 2 hours on my last invoice.
- Check this e-invoice XML and tell me what to fix.

## Tools

`list_companies`, `find_customers`, `list_invoices`, `get_invoice`, `create_invoice_draft`, `update_invoice_draft`, `create_credit_note_draft`, `send_invoice`, `stop_sending`, `validate_pint_ae_xml`

EZ Invoicing issues tax invoices. It does not move money or take payments.

Support: office@ez-invoicing.com · [Privacy](https://ez-invoicing.com/privacy.html) · [Terms](https://ez-invoicing.com/terms.html)
