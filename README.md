# Ekspedit Periodike — case study

![PHP 8](https://img.shields.io/badge/PHP-8-777BB4)
![MySQL](https://img.shields.io/badge/MySQL-PDO-4479A1)
![Vanilla JS](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E)

An internal web app for logging incoming periodicals (magazines, newspapers, comics…) that I designed and built
in my own time for my department at the **National and University Library in Zagreb**. It replaced a new Excel
spreadsheet every month with one shared database.

**Live demo (sample data):** https://ekspedit.tennisuper.com — click **"Uđi kao gost"** to log in as a guest.
The UI is in Croatian.

> **Why is there no source code here?** The production version runs on the library's own server.
> This repo explains what the app does and how it is built. The demo above runs the same app with made-up data.

![Search and edit](docs/screenshots/search.png)

---

## At a glance

<!-- TODO: total titles and issues since May 2026 from the production app -->

| | |
| --- | --- |
| In production | since **May 2026**, on the library's server |
| Daily users | **5–8** colleagues |
| Replaced | a separate Excel spreadsheet for every month |
| Approved by | the library's IT department, who deployed it on the institution's server |
| Team | **1** (me) |

## The problem

Every incoming issue of every periodical had to be typed into Excel by hand, in a new spreadsheet each month.
Finding out whether an issue had already arrived meant searching through several files, duplicates slipped
through, and building a yearly report meant copying data together from all the months.

## What it does

- **Barcode scanning** — scanning an issue's EAN-13 barcode finds the title straight away; the scanner just "types" into the search field
- **Search** by title, ISSN or barcode, with the last received issue shown for every title
- **New title or new issue** in a few clicks, with an automatic duplicate check
- **Batch entry** — enter a run of issue numbers for one title at once, with a number generator and a preview before saving
- **Reports and statistics** — per year and per category (magazine, newspaper, daily newspaper, official gazette, comic…), filter by date range and number of copies, view on screen or **export to Excel**
- **Admin** — user management, an activity log (logins, failed logins, entries, edits, deletions, exports) and a trash bin to restore deleted records
- Dark and light theme

## How it is built

- **PHP 8 + MySQL through PDO**, prepared statements for every query
- Plain JavaScript on the front end, no framework
- Passwords hashed with bcrypt, CSRF tokens on every form
- **Soft delete** — nothing is lost by accident; deleted records go to a trash bin
- Every change is written to the activity log, so the department always knows who entered or changed what

## How it was made

I work next to the people who use it, so it was built from their everyday feedback and kept improving as
colleagues asked for new features. Once it was stable, the library's IT department reviewed it and moved it
onto the institution's server.

## Screenshots

| Search and edit | Reports and statistics |
| --- | --- |
| ![Search](docs/screenshots/search.png) | ![Reports](docs/screenshots/reports.png) |

---

Built by **Damir Peer** · [github.com/PeeroZg](https://github.com/PeeroZg)
