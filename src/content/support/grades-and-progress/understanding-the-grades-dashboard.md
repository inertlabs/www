---
title: Understanding the Grades Dashboard
description: "What the widgets on your Helium Grades dashboard are showing you — your overall grade and GPA, at-risk classes, progress vs. pace, ungraded work, and grade trends."
category: grades-and-progress
publishedDate: 2026-05-19
updatedDate: 2026-12-24
---

The Grades dashboard surfaces four summary widgets — **Overall Grade**, **Progress vs. Pace**, **At-Risk Classes**, and **Pending Impact** — at the top of the page, followed by a grade trend graph and a per-class breakdown.

## Overall Grade

**Overall Grade** shows the current [term](/support/classes/setting-up-and-managing-classes/#terms)'s grade and its trend. Once the term has a grade scale and a class with credits has a grade, your **GPA** shows below it. Once more than one term counts, or you've added prior credits from your transcript, **All** shows too: your GPA across terms on the same grade scale. If something isn't counted, click the info icon to see why. See [Tracking Your GPA](/support/grades-and-progress/tracking-your-gpa/).

## At-Risk Classes

**At-Risk Classes** shows how many classes have an overall grade below a threshold you set. The label reads _All classes passing!_ when no classes are at risk. A class is included only after it has at least one graded assignment.

Click the widget to scroll to and expand the first at-risk class in the list below.

### Adjusting the At-Risk Threshold

  1. Open [**Settings → Preferences**](https://app.heliumedu.com/settings/preferences)
  2. Set the **At-risk threshold (%)** value
  3. Click **Save**

## Progress vs. Pace

**Progress vs. Pace** compares how much of your work has been completed to how much of the term has elapsed. Two bars show:

  * **Work** — the percentage of assignments completed in the current term
  * **Time** — the percentage of the term's date range that has elapsed

A status badge of _Ahead_, _On Track_, or _Behind_ compares the two. The status stays _On Track_ while your work is within the on-track tolerance of the time elapsed, in either direction. Before the term starts with nothing completed yet, or while the term has no assignments, the badge reads _Warming Up_. Once all your work is complete, it reads _All Done_.

A _Behind_ badge is yellow, and turns red once your completed work falls below your at-risk threshold's share of the work expected by now (with an 80% threshold, under 80% of the expected work).

### Adjusting the On-Track Tolerance

The same tolerance sets how far above your at-risk threshold the **Overall Grade** shows as a warning.

  1. Open [**Settings → Preferences**](https://app.heliumedu.com/settings/preferences)
  2. Set the **On-track tolerance (%)** value
  3. Click **Save**

## Pending Impact

**Pending Impact** shows the total number of ungraded assignments in the current term. The first badge with the class name shows the total number in that class, and the second badge below it shows the single assignment in that class that will have the most impact on your overall grade, marked with a lightning bolt. In a class without category weights, it's the one worth the most points, or the one due earliest when they're worth the same. When more than one class has ungraded work, click the first badge to cycle through the others.

## Grade Trend Graph

The grade trend graph plots your grades throughout the term. Click the **Graph settings** icon (gear) in the upper-right corner of the graph to open the settings panel.

### Switch between term view and individual class view

Select **Entire Term** to see all classes plotted together, or choose a specific class from the list to focus the graph on that class's grade trend alone. On **Entire Term**, a **Term GPA** line shows your term GPA on the right-hand axis.

Once more than one term has a GPA, or you've added prior credits, select **GPA Across Terms**, above **Entire Term**, to graph your **Term GPA** for each term and a running **All**.

### Auto-adjust to graded range

Check **Auto-adjust to graded range** to zoom the graph's X-axis to just the date range of your graded assignments, rather than spanning the term's full date range. This can make grade trends easier to read when grading is clustered within a shorter period. In **GPA Across Terms**, it shows only the terms that have a GPA.

### Grade Calculator

Click the calculator icon in the grade graph's header to see what you could get, or what you need, on your remaining work. See [Grade Calculator](/support/grades-and-progress/grade-calculator/).

## Per-Class Breakdown

Below the trend graph, each class shows its grade, its trend, its letter grade if it has a grade scale, and its grade point if it also has credits (e.g., "B+ &bull; 3.50 GP"), plus a breakdown table with one row per category, including:

  * **Contribution** — shown only for classes using weighted grading (see below)
  * **Graded** — how many assignments in the category have been graded
  * **Average** — the category's current grade

### How Contribution Is Calculated

**Contribution** shows each category's current share of the class's overall grade — not the weight configured for the category. It is calculated as `weight` x `current average` for each category, then normalized so all visible contributions sum to 100%. The mix shifts as more assignments are graded.

A category may show a smaller contribution than its configured weight if its current average is lower than the others, or larger if higher.

## Related Articles

  * [How Helium Calculates Your Grades](/support/grades-and-progress/how-helium-calculates-your-grades/)
  * [Tracking Your GPA](/support/grades-and-progress/tracking-your-gpa/)
  * [Setting Up Weighted Grading & Assignment Categories](/support/grades-and-progress/setting-up-weighted-grading-assignment-categories/)
  * [Grade Calculator](/support/grades-and-progress/grade-calculator/)
  * [Why Your Grade Graph Shows Sudden Drops or Spikes](/support/grades-and-progress/why-your-grade-graph-shows-sudden-drops-or-spikes/)
  * [Choosing a Grade Scale](/support/grades-and-progress/choosing-a-grade-scale/)
  * [Tracking Pass/Fail Classes](/support/grades-and-progress/tracking-pass-fail-classes/)
