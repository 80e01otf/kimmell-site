---
title: "FitDash: A Self-Hosted Fitness Dashboard"
date: 2026-11-19
layout: post
---
FitDash is a self-hosted dashboard that puts my weight, steps and calories on one page, styled after the early-2000s work of 2Advanced Studios.

## How I built it

It runs on a spare Windows 10 ThinkPad that was already always on as my Plex server. Each morning, Task Scheduler runs a Python job that collects my calorie data and rebuilds the page with pandas and Plotly. A small Flask form handles steps and weight, merging entries by date and rebuilding the dashboard on submit.

The page stacks three charts, with goal bands and color-coded markers for days outside my targets. A side panel summarizes the last 30 days, and JavaScript scales everything to fit the window without scrolling.

## What went wrong

- **Data collection:** the library I tried first for my calorie-tracking site returned 403 errors, so I switched to browser automation with Playwright. The session still expires every few weeks, so the script detects that and exits with a clear error.
- **Dependencies:** a Plotly upgrade, combined with a layering change, broke the page. I rolled back and kept Plotly below version 6.
- **Maintainability:** I built the page generator through many small patches, and it's due for a cleanup.

## What's next

I plan to pull weight automatically from a Withings scale and add an alert for expired sessions.

## Skills that I learned and refined

- **Automation:** Task Scheduler, batch files and Python
- **Web:** Flask, Plotly and JavaScript
- **Windows administration:** startup services and firewall rules limited to private networks
