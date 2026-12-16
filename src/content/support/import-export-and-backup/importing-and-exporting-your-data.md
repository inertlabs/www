---
title: Importing & Exporting Your Data
description: "Import and export your Helium data to back up, restore, or transfer your schedule between accounts."
category: import-export-and-backup
publishedDate: 2026-05-19
updatedDate: 2026-12-10
---

Helium lets you export your data as a JSON file, which can be used to archive your data or transfer it to another Helium account.

## Exporting Your Data

  1. Open [**Settings → Import/Export**](https://app.heliumedu.com/settings/import-export)
  2. Click **Export**

## Importing Data

> **Coming from another planner?** See our guides for moving your schedule into Helium from [iStudiez Pro](/support/import-export-and-backup/switching-from-istudiez-pro-to-helium/) or [myHomework](/support/import-export-and-backup/switching-from-myhomework-to-helium/).

  1. Open [**Settings → Import/Export**](https://app.heliumedu.com/settings/import-export)
  2. Click **Choose** and select your backup file
  3. Under **Import into**, keep **Create new terms**, or pick an existing [term](/support/classes/setting-up-and-managing-classes/#terms) to add the file's classes to it
  4. Click **Import**

Imported data is added alongside what's already in your account — in new terms, or in the term you picked — and does not overwrite anything.

## Importing a Calendar (.ics) File

You can also import a calendar (`.ics`) file — for example, one exported from Google Calendar, Apple Calendar, or another planner.

  1. Open [**Settings → Import/Export**](https://app.heliumedu.com/settings/import-export)
  2. Click **Choose** and select your `.ics` file
  3. Under **Import into**, pick where the entries should go:
     * A class — each entry becomes an assignment in that class
     * **Create a new class** — a class is created in that term, and each entry becomes an assignment in it
     * **Import as Events** — each entry is added to your Planner as an Event, not tied to a class
  4. Click **Import**

A calendar only carries your schedule and due dates, so imported assignments start out ungraded and uncategorized — you can fill those in as the term goes on. A repeating entry becomes a [repeating assignment](/support/calendar-and-schedule/repeating-assignments-and-events/) that runs through the class's end date (or the entry's own end), or a repeating event when imported as Events. If a repeating assignment would have more than 366 occurrences, the import stops and Helium tells you which entry repeats too many times.

> **Note:** A single `.ics` file imports into one place. If yours covers several classes, [connect your AI assistant](/support/getting-started/where-to-start-with-helium/#connect-your-ai-assistant) and it can sort the calendar into the right classes.

To keep a calendar in sync instead, add it as an [External Calendar](/support/sync-and-integration/how-to-sync-google-apple-or-other-calendars-into-helium-using-external-calendars/). For your LMS's calendar, see [How to Bring Your Canvas, Blackboard, or Other LMS Calendar into Helium](/support/sync-and-integration/how-to-bring-your-canvas-blackboard-or-other-lms-calendar-into-helium/).

## Sharing a Class

To give others a copy of a class or term without sensitive data (grades, completion, priorities, notes, reminders, attachments), share it with a link or a file instead of a backup. See [Sharing Classes](/support/classes/sharing-classes/).

## Moving Data to Another Account

  1. Export your data from the source account (steps above)
  2. Sign out and sign in to the destination account
  3. Import the backup file

## Data Transfer

Imports use the same JSON format as exports. To have your syllabi imported for you, [connect your AI assistant](/support/getting-started/where-to-start-with-helium/#connect-your-ai-assistant). To script it yourself, see [Using the Helium API](/support/sync-and-integration/using-the-helium-api/).

## Related Articles

  * [How to Bring Your Canvas, Blackboard, or Other LMS Calendar into Helium](/support/sync-and-integration/how-to-bring-your-canvas-blackboard-or-other-lms-calendar-into-helium/)
  * [How to Sync Google, Apple, or Other Calendars into Helium Using External Calendars](/support/sync-and-integration/how-to-sync-google-apple-or-other-calendars-into-helium-using-external-calendars/)
  * [Switching from iStudiez Pro to Helium](/support/import-export-and-backup/switching-from-istudiez-pro-to-helium/)
  * [Switching from myHomework to Helium](/support/import-export-and-backup/switching-from-myhomework-to-helium/)
  * [Sharing Classes](/support/classes/sharing-classes/)
  * [What Is Included in a Helium Backup (and What Isn't)?](/support/import-export-and-backup/what-is-included-in-a-helium-backup-and-what-isnt/)
  * [Re-Importing the "Example Schedule"](/support/import-export-and-backup/re-importing-the-example-schedule/)
  * [Where to Start with Helium](/support/getting-started/where-to-start-with-helium/)
  * [Using the Helium API](/support/sync-and-integration/using-the-helium-api/)
  * [Printing & Exporting to PDF or CSV](/support/import-export-and-backup/printing-and-exporting-to-pdf-or-csv/)
