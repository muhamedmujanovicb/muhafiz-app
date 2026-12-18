# Muhafiz

**Muhafiz** (مُحافِظ, "the one who preserves") is a hifz helper: a web app for tracking Qur'an memorization and keeping what you have memorized strong through regular revision.

It runs entirely in the browser. There is no account, no server and no tracking. Your progress stays on your device unless you export it yourself.

**Live app:** [https://muhamedmujanovicb.github.io/muhafiz](https://muhamedmujanovicb.github.io/muhafiz-app/)

## Screenshots

| Home | Surah | Progress |
|---|---|---|
| ![Home screen](screenshots/home.png) | ![Surah screen](screenshots/surah.png) | ![Progress screen](screenshots/progress.png) |

## Features

### Track every ayah
- All 114 surahs and 6,236 ayahs, with Arabic names, transliteration, meaning, juz and page in the Madani mushaf.
- Mark each ayah as **memorized**, **learning** or **not started**, one by one or as a range.
- Flag **tricky** ayahs, such as difficult transitions or similar verses (mutashābihāt).
- Personal notes for every surah.
- Search by name, meaning or number. Filter by status or juz, and sort by mushaf order, length or progress.

### Revision that comes back at the right time
- After revising a surah, rate it **Strong**, **Okay** or **Weak**. Muhafiz schedules the next revision from that rating:

  | Rating | Next revision |
  |---|---|
  | Weak | next day |
  | Okay | after 3 days |
  | Strong | after 5, 10, 20, then 30 days for each strong rating in a row |

- A revision pace setting (Intensive, Normal, Relaxed) makes the intervals shorter or longer.
- A **Due for review** list shows what needs attention today, with weak surahs first.

### Your own revision order
- Build revision lists in any order you like, from whole surahs, parts of surahs or single ayahs.
- Reorder by dragging, and keep several lists (for example Daily, Manzil, Weekend).
- **Up next** shows where you are in the cycle and counts completed rounds.
- Quick fill: all memorized surahs (from Al-Fatihah or from An-Nas), everything due now, or weak and tricky parts.

### Test yourself
- **Recall test:** recite a random memorized passage, or the ayah before it. Answering "Forgot" flags the ayah as tricky and makes the surah due tomorrow.
- **Surah order quiz:** which surah comes before or after another.

### See your progress
- Overall ring for the whole Qur'an, with an estimate in pages out of 604.
- A map of all 6,236 ayahs in mushaf order. Tap any square to see where it is.
- Juz completion grid, a chart of all 114 surahs by length, a 22-week activity heatmap and a memorized-over-time chart.
- Daily goal for new ayahs and a day streak.

### Milestones and goals
- 36 milestones across four groups: journey, surahs, juz and consistency.
- Personal goals with an optional target date, for example "Finish Juz ʿAmma before Ramadan".

### Comfortable to use
- Works on phones and desktops, with light, dark and automatic themes.
- Shows today's date in both the Gregorian and Hijri calendars.
- Works fully offline once opened.

## Your data

Progress is saved in your browser's local storage on the device you are using.

- **Export backup file:** downloads a `.json` file with all your progress.
- **Share backup / Copy as text:** for sending the backup to yourself on another device.
- **Import:** restores a backup. Importing **replaces** the progress on that device.

Muhafiz reminds you to back up if your last backup is more than a week old.

Local storage belongs to one browser and one address. Progress saved in the online version will not appear in a copy opened from a file, and the other way round. Use export and import to move it.

## How to use it

**Online:** open the live link in any modern browser. On a phone, add it to your home screen so it opens like an app.

**Offline as a single file:**
1. Download `index.html` and copy it to your phone, for example into the Download folder.
2. In Chrome, type `file:///sdcard/Download/index.html` in the address bar and allow file access if asked. Opening it this way lets Chrome save your progress.
3. Bookmark the page so it is one tap away.

If the browser does not allow saving in the way the file was opened, Muhafiz shows a warning, so that progress is not lost without notice.

## Built with

- Plain HTML, CSS and JavaScript, with no frameworks, libraries or build step.
- Browser `localStorage` for saving, and `Intl.DateTimeFormat` for the Hijri date.
- Canvas for the ayah map, and SVG for the charts and icons.

## Notes on the data

- Ayah counts follow the standard Hafs count (6,236 ayahs).
- Juz boundaries and starting pages follow the Madani mushaf (604 pages). Page estimates are approximate.
- Surah classification as Meccan or Medinan follows one common convention. Scholars differ on a few surahs, including Ar-Raʿd, Ar-Rahman, Al-Insan and Az-Zalzalah.
- Muhafiz does not include the Qur'anic text itself. It is a tracker to use alongside your mushaf and your teacher.

## How this was built

Muhafiz was built with the help of AI coding tools. I came up with the idea, decided on the features, tested and refined it, and I understand how the code works.

## License

Released under the MIT License. See [LICENSE](LICENSE).
