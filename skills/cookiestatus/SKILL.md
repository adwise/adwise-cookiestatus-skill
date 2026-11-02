---
name: cookiestatus
description: Use when a question depends on what browsers do to cookies, storage or trackers by default (Safari ITP, Firefox ETP, Brave Shields, Edge tracking prevention, Chrome), such as cookie lifetimes or caps, third-party cookies, partitioning, CHIPS, Storage Access API, CNAME cloaking, fingerprinting, referrer trimming, or when tracking, attribution or consent data differs per browser.
---

# Cookie Status

## Overview

[Cookie Status](https://www.cookiestatus.com/) tracks the default tracking protections of Brave, Chrome, Edge, Firefox and Safari. Every claim lives in YAML on GitHub with its own sources and `checked` date. Read that data live instead of answering from memory: browser behavior changes every few weeks, and your training data is older than the latest release.

## Fetching the data

Base URL: `https://raw.githubusercontent.com/cookie-status/cookie-status-dev/master/`

Fetch with `curl -fsSL <url>` so you get the exact text. Use WebFetch only when no shell is available; it summarizes and can drop version limits.

| File | Use it for |
|---|---|
| `data/status/<browser>.yaml` (`brave`, `chrome`, `edge`, `firefox`, `safari`) | What a browser does today, per row |
| `data/features.yaml` | Row ids and the question each row answers |
| `data/history.yaml` | Dated changes ("what changed since X"). Not sorted: sort by `date` yourself |
| `https://api.github.com/repos/cookie-status/cookie-status-dev/commits?path=data/status/<browser>.yaml` | When the site changed a claim that has no `history.yaml` entry. That is the update date of the site, not the browser release date |
| `data/statuses.yaml`, `data/glossary.yaml` | Meaning of a status, definitions of terms |
| `content/learn/*.md`, `content/features/<row>.md` | Background: partitioning, testing your own site, tracking techniques |

Row ids: `classification-of-known-trackers`, `tracker-blocking`, `third-party-cookies`, `first-party-cookies`, `other-third-party-storage`, `other-first-party-storage`, `cname-cloaking`, `fingerprinting`, `referrer`, `other`.

A comparison across browsers needs one status file per browser. Fetch them in parallel.

## Answering

For each claim you rely on, give one compact line:

**Browser, row** (`status`, checked `<date>` or "not re-checked recently" if the row has none): claim text close to verbatim, including `appliesTo`. Source: `<source title>`. `https://www.cookiestatus.com/<browser>/#<row-id>`

Keep `appliesTo`: a claim limited to "Safari 27.2+" says nothing about 27.1.

Then add your own interpretation for the user's case, marked as interpretation.

Scope of the data: default settings in normal browsing, desktop. Private modes and opt-in settings are not covered. On iOS and iPadOS every browser uses WebKit and gets Safari's protections.

## When fetching fails

Say that the live data could not be read. Anything you then answer from memory is marked as unverified and possibly outdated, with a link to https://www.cookiestatus.com/ so the user can check.

## Common mistakes

| Mistake | Reality |
|---|---|
| Reading `new: true` as "the browser changed this" | It marks what changed in the site's last update, which can be a re-check. Use `history.yaml` for browser changes |
| Merging `document.cookie` and `Set-Cookie` limits | Many rows treat them differently. Keep them apart |
| Dropping the request type | E.g. Safari's CNAME exception covers the response to a top-level navigation, not every `Set-Cookie` |
| Treating one browser's row as "Chromium behavior" | Brave and Edge add their own protections on top of Chromium |
