<div align="center">

<img src="docs/logo.svg" width="96" alt="A Better Book Tracker logo">

# A Better Book Tracker

**Reading List & Reading Log: what to read next, how long it takes at your speed, and your year in books**

![Version](https://img.shields.io/badge/version-2026--12--12%20mk5-0F766E)
![Single file](https://img.shields.io/badge/single%20file-HTML-134E4A)
![No account needed](https://img.shields.io/badge/no%20sign--up-required-334155)
![PageVault ready](https://img.shields.io/badge/PageVault-ready-2563eb)
![License: MIT](https://img.shields.io/badge/license-MIT-16a34a)

**[▶ Open it online](https://seanwithanai.github.io/A-Better-Book-Tracker/)** · nothing to install · your data stays on your device

*by SeanwithanAI*

</div>

![Library: book covers with status, excitement, readers' rating and how long each book takes at your reading speed](docs/screenshots/library.png)

---

## Overview

A Better Book Tracker keeps your to-read list, your reading log and your reviews in one place. Every book shows how long it will take **you**, worked out from its length and your own reading speed, so you can pick a book that fits the time you have, plan a year of reading around your real hours, and see your year in books when it's done. It's all in one HTML file, with nothing to install and no sign-up.

It's a sibling of [A Better Backlog Tracker](https://github.com/SeanwithanAI/A-Better-Backlog-Tracker) (the same idea, for games), with the same clean look: Day or Dark, one accent color for what you can tap, and on phones an app-style tab bar at the bottom.

## Features

- **Reading time at your speed.** Every cover shows a badge with how long the book takes you (⏱ 6h 40m, 🎧 for audiobooks, and what's *left* once you've started), in your library and in search results. Every book's time is its words divided by your words per minute (wpm). Words come from the book's word count if you enter one, or its pages × words a page (250 by default). Change your speed any time from the **wpm** button at the top, and every time in the app, the year plan and Up next update at once. A book can have its own speed too, for dense non-fiction or a book in a language you're learning.
- **Find your speed.** Not sure what it is? Take the built-in **2-minute reading test** (an original passage, with one quick question to catch skimming), use the research average (238 wpm for non-fiction, 260 for fiction), or let your reading log work it out: log a few sessions with the page you're on and the minutes you read, and the app suggests your real speed. Your speed history is kept.
- **Audiobooks too.** Set each book's format to 📖 print, 📱 ebook or 🎧 audiobook. Audiobooks use their real length divided by your playback speed (1×, 1.25×, 1.5×…); without a length, the app estimates it from the words at a typical narration speed. Up next can pick just books to read or just books to listen to.
- **Categories.** Fantasy, Non-fiction, Classics… start with a sensible set, then add, rename (every book follows) or delete your own. Books get suggested categories from their Open Library subjects. Filter the library by category and format, and see what you read most in your Year in review.
- **Find books.** Search [Open Library](https://openlibrary.org), the free, open book catalog (no key needed), by title, author, ISBN (10 or 13 digits, dashes or not) or a store link: paste an Amazon book link and it looks the book up by its ISBN. Books it doesn't have yet (new releases can take a while to reach it) are looked up on Google Books instead, and **Not here? Search Google Books** checks there any time. See the cover, description, page count, readers' rating, and how long it takes to read or listen to at your speeds before adding it.
- **Up next.** One clear pick for what to read next, plus backups, each with the reasons (*"Next in a series you love"*, *"By Brandon Sanderson, who also wrote The Way of Kings"*). Choose how much time you want to commit: quick (under 5 hours at your speed), medium or long. It learns from your ratings and reviews, knows to read a series in order, and has a **Wildcard** for a book readers love that's outside your usual. **Not for me…** hides a book for two weeks, for good, or teaches picks to show fewer like it. **Copy my taste** puts your ratings and to-read list into text you can paste into an AI chat for a second opinion; the app never sends it anywhere.
- **How was it?** After you finish a book, rate it (😍 🙂 😐 👎 and stars) and say what worked: plot, characters, writing, pacing, world-building, ideas, narration… Every review changes the picks and the **Your taste so far** summary.
- **Year plan.** Set a goal (*read 24 books*) and how many hours a week you can read (it shows the minutes a day). The plan fills the year month by month from your to-read list, using each book's time at your speed. Add **category goals** (*at least 4 non-fiction*), mark a book **📌 must read** and the plan makes room, and 🔥 **can't-wait** books get as many spots as your hours allow. Books that aren't out yet start the month they come out. If the goal doesn't fit, it shows how many hours a week you'd need. Below it, a blurred tile hides the year you'll finish your whole to-read list at the rate you read now. Brave enough? Tap **Ready to be depressed?**
- **Reading log with a calendar.** Log the day you read, the page you're on (or how far into an audiobook), the minutes you read and where the book stands. See covers on the days you read, ▶ starts and 🏁 finishes, and a counter of books finished this year against your goal.
- **Year in review.** Books finished, pages, hours and words read, longest streak, average rating, favorite, biggest book, quickest finish, longest journey, most-read author, books and pages month by month, every book's start-to-finish timeline, categories and formats. A banner announces it each December.
- **Import from Goodreads or StoryGraph.** Bring your library over with your ratings, reviews, dates, formats and to-read list, and optionally your shelves or tags as categories. Your ratings teach Up next what you like right away. Books you already have are updated, never doubled. Covers, page counts and subjects are then filled in automatically from Open Library (or Google Books for books Open Library doesn't have). A plain list (*Dune by Frank Herbert*, one per line) works too, with optional details after a `|`: `The Hobbit by J.R.R. Tolkien | 95,356 words | 310 pages | series Middle-earth #1 | category Fantasy`, and `audiobook 11h 5m`, `ebook` or `isbn 978…`.
- **Your own covers.** Upload a cover (portrait, 2:3) or paste a link to one. In PageVault it's saved on your server.
- **Made for your phone too.** Big tap targets, a bottom tab bar, and book windows that fit above the on-screen keyboard. **Day**, **Dark** or **Auto** in Settings. It uses your device's own fonts, so nothing loads from outside.
- **Private by design.** No account, no tracking, no ads. Your data stays on your device (or your own PageVault server). The only thing that goes online is the book lookups you choose: Open Library, and Google Books only when Open Library doesn't have a book or you ask for it.

## Screenshots

| Up next | Year plan |
|---|---|
| ![Up next: the top pick with its reasons, and other good picks](docs/screenshots/upnext.png) | ![Year plan: a goal, weekly hours and a category goal, with books laid out month by month](docs/screenshots/plan.png) |

| Year in review | Reading speed |
|---|---|
| ![Year in review: books finished, pages, hours and words read, highlights, and books and pages month by month](docs/screenshots/review.png) | ![Reading speed: your words per minute, the reading test, the speed your log measured, and listening settings](docs/screenshots/speed.png) |

<sub>Sample books, in Dark. These show the plain covers the app draws for a book without cover art; online, covers come from Open Library.</sub>

## How reading time is worked out

| Book | Time |
|---|---|
| Print or ebook with a word count | words ÷ your wpm |
| Print or ebook with a page count | pages × words a page ÷ your wpm (marked ≈) |
| No page count yet | 300 pages is assumed until you add one (marked ≈) |
| Audiobook with a length | length ÷ your playback speed |
| Audiobook without a length | words ÷ narration speed (155 wpm) ÷ your playback speed (marked ≈) |
| A book you've started | the part you haven't read yet |

A Google Books key, if you add one, is saved with your data and in your backups, and only sent to Google Books.

Defaults, all changeable under the **wpm** button: **238 words a minute** (the average adult silent reading rate for English non-fiction in [Brysbaert's 2019 review of 190 studies](https://doi.org/10.1016/j.jml.2019.104047); 260 for fiction), **250 words a page** (a common rule of thumb for a paperback), **155 words a minute** narration (audiobooks are usually narrated at about 150–160) and **1×** playback.

Year in review counts the sessions you logged, plus the part of each finished book you didn't log, at your speed. That way, marking a book finished still adds its pages, words and hours to the year you finished it.

## Importing from Goodreads or StoryGraph

**Goodreads** (on a computer; the phone app can't export): **My Books → Import and export** (under Tools) **→ Export Library**, then download the .csv file when it's ready.

**StoryGraph**: **Manage Account → Export** (the User Export page), then download the .csv file.

In the tracker, go to **Find books → Import from Goodreads or StoryGraph**, tick **Use my shelves (or tags) as categories** if you want them, and choose the file. Covers, page counts and subjects are then added automatically from Open Library, or Google Books when Open Library doesn't have a book (one book at a time, so a big library takes a few minutes; you can close the window and it keeps going).

**What comes over:** status (to-read, currently reading, read, did not finish, paused), your rating and review, start and finish dates, format (audiobook, ebook or print), page count (Goodreads), moods (StoryGraph, used for picks) and the series name and number from Goodreads titles like *The Way of Kings (The Stormlight Archive, #1)*. Importing again is safe.

## Getting started

1. Open `A-Better-Book-Tracker-<date>.html` in any modern browser, use the [web link](https://seanwithanai.github.io/A-Better-Book-Tracker/), or open it from **PageVault**.
2. Set your reading speed: tap **238 wpm** at the top and take the reading test, or type your own.
3. Add books from **Find books**, or **Import from Goodreads or StoryGraph**.
4. Give books categories and say how excited you are about each one. Check **Up next** when you can't decide.
5. When you read, log it in **Reading log** (the page you're on and the minutes you read). When you finish, answer *How was it?*

## Opening the file on your devices

**Easiest: the web link.** Open **[seanwithanai.github.io/A-Better-Book-Tracker](https://seanwithanai.github.io/A-Better-Book-Tracker/)** on any phone, tablet or computer. It's this same app, served by GitHub, and it always has the newest version. Your data is saved in that browser on that device, just like the downloaded file. There's no account and no tracking. On iPhone or iPad, open it in Safari, tap **Share** (on iOS 26 and later, tap **•••** first), then **Add to Home Screen** to keep it like an app. **Do this on iPhone and iPad:** Safari can erase a website's saved data if you go 7 days of using Safari without opening it, but it keeps the data of pages added to the Home Screen. The app reminds you once. On Android, use Chrome's **⋮ → Add to Home screen**.

Prefer to keep your own copy of the file? Download `A-Better-Book-Tracker-<date>.html`: open it in the file list above, then use the **Download raw file** button (↓) at the top right of the file view.

**Desktop (Windows, macOS, Linux)**
1. Download the file and move it somewhere permanent, like Documents.
2. Double-click it. It opens in your default browser (Chrome, Edge, Firefox, Safari and Brave all work).
3. Bookmark it, and always open it the same way: same file, same place, same browser. Your data is saved in that browser for that file, so a copy in another folder or another browser starts empty.

**iPhone and iPad**
**Because of iOS, an HTML file saved on your iPhone or iPad can't be opened in Safari.** Use the web link (recommended), or PageVault: open the app's PageVault link in Safari, tap **Share**, then **Add to Home Screen**. Your data is then saved on your server and syncs with your other devices.

**Android**
1. Download the file in Chrome.
2. Open it from Chrome: **⋮ → Downloads** and tap the file (or from the Files app, **Open with → Chrome**).
3. Turn on backups (the app reminds you every 7 days), or use **PageVault** so your data lives on your server instead.

**Moving to another device:** download a backup in the app, open the same version on the new device, and restore the backup there. With PageVault there's nothing to move.

## Where your data is stored

In PageVault, book lookups go through your server (PageVault 2026-12-12 or newer); with an older PageVault the app asks Open Library and Google Books directly.

| Opened from… | Saved to | Badge shown under the app's name |
|---|---|---|
| **PageVault** | Your own server only, separately for each signed-in person. Nothing is kept in the browser. No backup reminders. | *Saved to your server* |
| **A local file or the web link** | This browser only, in the browser's large storage (your books and your uploaded covers), with room for years of reading. The app asks the browser to keep its data rather than clear it to free up space. Use **Settings → Back up** to keep a copy; a reminder appears after 7 days without one. | *Saved on this device only* |

With uploaded covers, a backup is a .zip (your data plus each cover as an image file); without them it's a .json file. **Settings → Download app + data** gives one zip with this version of the app and a backup.

## Versioning

Only the newest release is kept in the repo: `A-Better-Book-Tracker-2026-12-12-mk5.html`. Each new release replaces it, and `docs/index.html` (what the web link opens) is updated to match. Your data isn't stored in the file, so moving to a new release keeps it (if you use the downloaded file, open the new one the same way as before, in the same browser, and download a backup first to be safe).

Releases are named with their date. The first release of a day is just the date; later releases that same day add `mk1`, `mk2`, `mk3`… (the count starts over each day). The version is also shown inside the app.

### Changelog

| Version | Notes |
|---|---|
| **2026-12-12 mk5** | **Your edition.** Each book can note which edition you own (for example *Deluxe Pocket Boxed Set*), shown under the author. Pages you set or clear by hand are now never replaced by an automatic lookup, so a pocket or leather edition doesn't get a regular paperback's page count. |
| **2026-12-12 mk4** | **Reading time on every cover.** Each book's cover in the library shows a badge with how long it takes you at your speed (⏱ 6h 40m; 🎧 and your listening speed for audiobooks; ≈ when the length is estimated). Once you've started a book it shows what's left (⏱ 2h 10m left), and finished books show how long they took. Search results show the time before you add a book, and Up next's other picks list it on the right. |
| **2026-12-12 mk3** | **Covers on their own.** Books added from a list, an import or by hand now get their cover, page count and subjects automatically in the background (Open Library first, then Google Books), instead of waiting for you to tap **Look them up**. Books already in your library without a cover are looked up the next time you open the app, and a book with no match is tried again after a week. A book without a cover has a **Find cover & details** button in its window. If Google Books is busy, the lookup carries on with the next book instead of stopping. |
| **2026-12-12 mk2** | **Google Books, without the "busy" errors.** Without a key, every app that uses Google Books shares one small daily allowance, which often runs out; that's what "Google Books is busy" meant. Add your own free key in **Settings → Google Books key** (steps are in the app; no card needed) for 1,000 lookups a day. The message now explains this and suggests searching by ISBN. **Paste a store link**: an Amazon book link (or any link with an ISBN in it) finds the book by its ISBN; boxed sets are flagged, with a tip on adding each book separately. **Lists with details**: in Import → From a list, add word count, pages, series and number, format, audiobook length, ISBN or categories after a `|`. A list line starting with a number (like *1984*) keeps its title. |
| **2026-12-12 mk1** | **Search by ISBN.** Type or paste an ISBN with or without dashes, 10 or 13 digits (for example `978-0857508294` or `0857508296`), and it finds the book: both forms are tried on Open Library, then Google Books, then Open Library's own record for that ISBN. ISBNs from imports are kept in the 13-digit form, so the same book matches however it was entered. |
| **2026-12-12** | **Finding books works everywhere.** Search failed with an Open Library error when the app ran in PageVault, because PageVault didn't pass book lookups along yet: PageVault 2026-12-12 does, and with an older PageVault the app now asks Open Library directly instead. Books Open Library doesn't have yet (new releases like *Journey Across Japan* can take a while to reach it) now come from Google Books automatically, and **Not here? Search Google Books** checks there any time. **Look them up** for imported books tries Google Books too. Clearer messages when a lookup fails, with a link to add the book by hand. |
| **2026-12-09** | First release. Library with categories and formats, reading time at your words per minute (with a reading test, the research average, or your speed measured from your log), audiobooks at your playback speed, Open Library search and covers, Up next picks that learn from your reviews, year plan with category goals, reading log with a calendar, Year in review, and import from Goodreads, StoryGraph or a list. |

## License

[MIT](LICENSE). Book data and covers from [Open Library](https://openlibrary.org) and [Google Books](https://books.google.com).
