# Invoice Maker

VAT invoices and quotations for small businesses in Oman and the UAE. The invoice is drawn live beside the form as you type. Works in English and Arabic.

![Invoice Maker](docs/screenshot.jpg)

## Features

- **Oman and UAE presets:** OMR with 3 decimals and VATIN, or AED with 2 decimals and TRN; VAT 5%
- **Four documents:** tax invoice, simplified tax invoice, quotation and tax credit note (English and Arabic titles)
- **VAT per line:** 5%, 0% zero-rated or exempt, with totals by rate
- **Checks before you issue:** seller VAT number, unique sequential number, dates, customer, at least one item, no negative amounts
- **Credit notes:** started from a saved invoice, with its number, date and the reason; a check warns when the credit is more than what is left on the invoice
- **Numbering:** `INV-2026-0001`, `QUO-2026-0001` and `CN-2026-0001`, counted from your saved documents
- **Saved invoices:** save, open, duplicate, search and delete
- **Backup:** download all saved invoices as one file and restore it on another browser or device; a reminder appears after 5 changes or 7 days without a backup
- **Output:** download a print-ready page (open it and print to PDF), download JSON, or copy as text
- **Full Arabic screen:** the button at the top switches everything between English and Arabic, right to left, including the invoice and the downloads; add `?lang=ar` to the address to open it in Arabic
- **Light and dark mode**, phone-friendly layout

<img src="docs/screenshot-mobile.jpg" alt="Invoice Maker on a phone in dark mode" width="300">

<img src="docs/screenshot-arabic.jpg" alt="Invoice in Arabic, right to left" width="520">

## Run

It is one static file with no build step.

```bash
git clone https://github.com/itsmefaijas/invoice-maker.git
cd invoice-maker
python3 -m http.server 8000   # or open index.html directly
```

Then open http://localhost:8000. Outside claude.ai, invoices are saved in the browser's localStorage, so they stay on that browser only.

## Test checklist

- [ ] Fill a tax invoice with three items; check subtotal, VAT and total by hand
- [ ] Switch Oman ↔ UAE: currency, decimals and VATIN/TRN label change
- [ ] Mix 5%, zero-rated and exempt lines: VAT shows per rate
- [ ] Save twice with the same number: the second save is refused
- [ ] Quotation: title, "Valid until" and `QUO-` number
- [ ] Credit note from a saved invoice: `CN-` number, original invoice shown, warning when the credit is too high
- [ ] Download a backup, open the page in a private window and restore it: invoices and business details return; restoring twice adds nothing
- [ ] Reload the page: saved invoices and your business details are still there
- [ ] Download the page, open it and print to PDF; Arabic title renders
- [ ] Press العربية: the screen, checks, messages and invoice turn Arabic and right to left; the choice is kept after a reload
- [ ] A native Arabic speaker has read the wording
- [ ] Phone width (390px): no sideways scrolling
- [ ] Light and dark mode

## Security notes

- No API keys, no backend calls, no tracking.
- Every value typed into the form is escaped before it is drawn, so pasted HTML cannot run.
- Data stays in the browser (or in the user's own claude.ai storage when run there). Clearing browser data deletes it, so keep a recent backup file. The file is not encrypted: store it somewhere private.
- Backup files are checked before use: unknown fields are dropped, totals are worked out again, and an invoice whose number is already used is skipped.

## Limits

- Basic tax-invoice checks only. It is **not certified for Oman's Fawtara e-invoicing** and does not produce the structured XML or QR code an e-invoicing system may require. Confirm current Oman Tax Authority and UAE FTA rules with your tax adviser.

## Roadmap

- Logo upload
- Mobile app version (Expo)

## Credits

Made by Faijas · [AutoTechServe](https://autotechserve.com/)

## License

[MIT](LICENSE)
