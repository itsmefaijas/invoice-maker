# Invoice Maker

VAT invoices and quotations for small businesses in Oman and the UAE. The invoice is drawn live beside the form as you type, with English and Arabic titles.

![Invoice Maker](docs/screenshot.jpg)

## Features

- **Oman and UAE presets:** OMR with 3 decimals and VATIN, or AED with 2 decimals and TRN; VAT 5%
- **Three documents:** tax invoice, simplified tax invoice and quotation (English and Arabic titles)
- **VAT per line:** 5%, 0% zero-rated or exempt, with totals by rate
- **Checks before you issue:** seller VAT number, unique sequential number, dates, customer, at least one item, no negative amounts
- **Numbering:** `INV-2026-0001` and `QUO-2026-0001`, counted from your saved documents
- **Saved invoices:** save, open, duplicate, search and delete
- **Output:** download a print-ready page (open it and print to PDF), download JSON, or copy as text
- **Light and dark mode**, phone-friendly layout

<img src="docs/screenshot-mobile.jpg" alt="Invoice Maker on a phone in dark mode" width="300">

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
- [ ] Reload the page: saved invoices and your business details are still there
- [ ] Download the page, open it and print to PDF; Arabic title renders
- [ ] Phone width (390px): no sideways scrolling
- [ ] Light and dark mode

## Security notes

- No API keys, no backend calls, no tracking.
- Every value typed into the form is escaped before it is drawn, so pasted HTML cannot run.
- Data stays in the browser (or in the user's own claude.ai storage when run there). Clearing browser data deletes it: download JSON copies of invoices you need to keep.

## Limits

- Basic tax-invoice checks only. It is **not certified for Oman's Fawtara e-invoicing** and does not produce the structured XML or QR code an e-invoicing system may require. Confirm current Oman Tax Authority and UAE FTA rules with your tax adviser.
- No credit notes yet.

## Roadmap

- Credit notes linked to an invoice
- Logo upload
- Mobile app version (Expo)

## Credits

Made by Faijas · [AutoTechServe](https://autotechserve.com/)

## License

[MIT](LICENSE)
