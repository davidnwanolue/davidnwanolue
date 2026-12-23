[← Profile](https://github.com/davidnwanolue)

# Raftivo

[Open the interactive demo ↗](https://raftivo-demo.pages.dev/)

I wanted to find out whether Irish tradespeople would use a reminder tool if they could keep their existing invoices. I contacted local businesses for feedback and chose an import-first workflow for the demo.

## The balance is the important number

A fictional invoice totals €1,060. The customer has paid €200. A reminder for the original total would overcharge them by €200.

1. Choose a sample or import a fictional invoice PDF in the browser.
2. Check the customer, invoice number, outstanding balance and due date.
3. Correct any errors before generating the reminder. In this example the balance should be **€860**.

## My contribution and checks

I specified local PDF processing, editable fields and a review step. AI coding tools helped implement the Next.js and TypeScript application and the separate browser demo. The PDF importer runs on the device. The demo simulates follow-ups and does not send emails or take payments.

Playwright checks use fictional invoices, including partial payments, multi-page documents and unsupported files. One check compares browser storage before and after the import workflow. Scanned or unreadable files may require manual entry.

The next question for a user test is whether someone can spot and correct a wrong balance without instructions.
