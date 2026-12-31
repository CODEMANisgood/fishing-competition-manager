# Fishing Competition Manager

A website for running fishing contests with a live online leaderboard.

## Features

- Anyone can create a contest by choosing its name, scoring rule and PIN
- Anyone can follow a contest without signing in; the page updates every few seconds
- Four scoring rules: heaviest single fish, total weight, longest fish, most fish caught
- Weight and length are both optional, so a contest works without a scale
- Ending a contest announces the winner and shows statistics
- Photo uploads, a catch log with CSV download, and a list of finished contests

## How it is built

The site is one file, `index.html`, in plain HTML, CSS and JavaScript. Contests are saved in a Firebase Realtime Database. `firebase-rules.json` holds the database rules, which only accept changes to a contest from someone who has its PIN.

## Set up your own copy

1. Create a Firebase project and add a Realtime Database in locked mode.
2. In the database's Rules tab, replace everything with the contents of `firebase-rules.json` and publish.
3. In `index.html`, set `DATABASE_URL` to your own database's address.
4. Upload `index.html` to a static host such as Netlify.

The page and the rules must match, so update them together.

## Good to know

- A lost PIN cannot be recovered from the site.
- Anyone who has the site's link can create a contest.
