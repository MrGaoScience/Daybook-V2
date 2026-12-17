# Daybook — teacher planner

A personal teacher planner that runs in your browser: timetable (1- or 2-week, or a rotating day cycle) with built-in NSW public school term dates and week numbers, daily notes, daily and weekly views with your school's bell times (breaks included), lesson planning, one-day changes, duties, a work tracker with private student links, room layouts you draw yourself with seating plans for each class, cover packs and tasks.

Your data is saved **only in the browser on the device you use**. Nothing is sent to GitHub or anywhere else. Anyone who opens your site sees an empty planner, not yours.

## Put it on GitHub Pages

1. Sign in at github.com and click **New repository**. Name it something like `daybook`. Choose **Public** (free GitHub Pages needs a public repository; your planner data still stays on your device).
2. On the new repository's page, click **uploading an existing file**, drag in all the files from this folder (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`), then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, choose the **main** branch and **/ (root)**, then click **Save**.
4. After a minute or two the page shows your address, e.g. `https://yourname.github.io/daybook/`. Open it and the setup wizard starts.

## Your timetable and one-day changes

Your timetable in **Setup → Timetable** is the default for every week of the term, and it only changes there.

On **Today** or **The week**, tap a free period or a break to change that one day only: add an extra class, a duty, or mark a class as not on. Picking a class takes you straight into planning that lesson. If a class with a plan isn't on that day, Daybook can move its plan and later lessons along by one. Changed periods show **This day only**, and **Back to timetable** undoes the change. In a lesson plan, **Change this period for this day** does the same thing.

## Install it like an app

- **iPhone / iPad:** open your address in Safari → Share → **Add to Home Screen**.
- **Android, Chrome or Edge on a computer:** use **Install Daybook** in Setup, or the browser menu's *Install app*.

Once installed it works offline.

## Auto-save to a file (recommended on a computer)

In Chrome or Edge on a computer, go to **Setup → Your data**. Daybook then saves every change to the file you choose, so clearing cookies or site data can't wipe your planner. Put the file in your OneDrive folder if you can.

- **Start a new save file:** makes a fresh file for your planner.
- **Keep saving into an existing file:** keeps your planner as it is now and saves it into a file you pick, such as an old backup.
- **Load a Daybook file:** replaces your planner with what's in the file, then keeps saving into it.

When you use **Restore from backup**, Daybook asks whether to keep auto-saving into that backup file.

**Two computers, one file:** you can point a home and a school computer at the same file in OneDrive. When you come back to Daybook, it loads anything newer from the other computer. If the file was changed elsewhere before this computer saves, Daybook won't save over it: it asks whether to load the newer changes or keep this computer's version. It can't merge edits made on both computers at the same time.

If your browser data ever gets cleared, open Daybook and choose **Open my Daybook file**. After restarting the browser, Daybook may ask you to tap **Reconnect file** once.

If you use the same file on two computers through OneDrive, use one at a time: Daybook loads the newer copy when it opens.

## Keep your data safe

- Clearing your browser's history or site data erases the planner. **Setup → Download backup** saves a file you can keep in OneDrive or Google Drive. Setup shows when you last backed up.
- Each device and browser has its own copy. To move to another device, download a backup on the first one and use **Restore from backup** on the other.
- On iPhone, Safari can clear data from websites you haven't opened for a few weeks. Installing it on your home screen avoids this.

## Moving from Daybook-main or Daybook-V2

This version reads the same saved data as both, so nothing needs converting. Put it in your existing Daybook repository in place of the old files.

If both Daybook and Daybook-V2 are on the same GitHub account, they share one storage area in the browser, because every site under `yourname.github.io` does. Each one would overwrite the other's planner and offline files. Delete the V2 repository, or turn off its GitHub Pages, once you've moved across.

## Updating the app later

If you change `index.html`, also change `VERSION` at the top of `sw.js` (e.g. `daybook-v2`) so installed copies pick up the new version. Your saved data isn't affected.

## NSW term dates

The built-in calendar covers NSW public schools (Eastern division) for 2026 and 2027, taken from education.nsw.gov.au. When the department publishes later years, add them to `NSW_RAW` near the top of the script in `index.html` (same format), or switch to "Enter my own term dates" in Setup.

## Importing your timetable from a photo

Photo import uses Claude to read the picture, so it only works in the Claude version of Daybook. Import your timetable there, use **Setup → Download backup**, then **Restore from backup** in this copy.

## Student work links

Each class has a Work tracker tab. Every student's link opens this site and shows only their own ticks, read-only. Their ticks are packed into the link itself, so nothing is stored online and no other student's work is in it. Links are a snapshot: after you tick more work, copy the links again and resend them.

If you use the Claude version too, enter this site's address (e.g. https://yourname.github.io/daybook/) in the Work tracker there, so its links open here. Keep this copy updated with the latest zip so the student page is available.

## Live student links (Google Sheet)

By default student links are snapshots. To make them live, open any class's Work tracker, expand **Make links live with a Google Sheet**, and follow the four steps: make a Google Sheet, paste in the script Daybook copies for you (your secret key is already in it), deploy it as a web app (Execute as: Me, Who has access: Anyone), and paste the web app URL back into Daybook.

After that, ticks you make in this copy of Daybook reach students' pages within a few seconds. The sheet stores a random code per student, the class name, work titles, due dates and ticks — no student names. If you change the script later, deploy a new version (Deploy → Manage deployments → Edit → New version) so the URL stays the same.
