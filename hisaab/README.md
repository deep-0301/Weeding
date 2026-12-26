# Deep & Hinal · Lagna Hisaab (લગ્ન હિસાબ)

A simple one-page expense book for the groom side (વરપક્ષ) of our Gujarati wedding (28 Jan 2027), in Gujarati and English (toggle at the top right). It runs entirely in the browser (no server, no login) and works on GitHub Pages.

## What it does
- **Expenses by category**: venue, catering & Gujarati thali, mandap decor, gorji/maharaj, dhol & garba singers, photo/video, panetar/gharchola/sherwani, jewellery, makeup & mehndi, kankotri, gifts & mameru, transport, guest stay, other. Categories can be renamed, added or removed.
- **Daily tab**: one day at a time, with that day's total and month total. Each shop payment is its own entry and they add up under their category. "Save and add another" keeps the day and category for the next shop. It shows the same expenses as the other tabs, so nothing is counted twice.
- **Receipt reading**: "Add from receipt" in the Daily tab takes a photo or PDF. Claude reads the shop, amount, date and category into the form, and nothing is saved until you check it and press Save. It needs your own Claude API key, typed in once and kept in that browser only. This page is public, so never put a key in the code. The receipt file itself is not stored in the book.
- **Totals by category** on the Overview: total, paid, still to pay and share of the whole.
- **Payments**: total, advance paid, balance, due date, payment mode, status (Pending, Advance paid, Paid, Overdue).
- **History**: each phone asks for the user's name once; every add, change, mark-paid and delete is logged with who and when (History tab, CSV export).
- **Export** to CSV (Excel / Google Sheets) and JSON backup / restore.
- **Mobile first**: bottom tabs, a floating Add expense button, expense cards and a bottom-sheet form with the amount first.
- **Gujarati and English**: toggle at the top right.

Styled to match the invitation site (deep-0301.github.io/Weeding).

## Run it
Live at https://deep-0301.github.io/Weeding/hisaab/ once merged into `main` (served by the same GitHub Pages site as the invitation).

Data is stored in the browser's localStorage on that device. Use **Setup & Export → Save backup** regularly.
