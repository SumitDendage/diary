# Lumière — Personal Diary

A private, offline-first diary and self-growth journal in a single HTML file. No sign-up, no server: everything is stored in your browser's `localStorage`, behind a PIN lock screen.

<!-- live:start -->
[![Live demo](https://img.shields.io/badge/Live%20demo-sumitdendage--projects.netlify.app%2Flumiere--diary-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://sumitdendage-projects.netlify.app/lumiere-diary/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Live demo: [sumitdendage-projects.netlify.app/lumiere-diary](https://sumitdendage-projects.netlify.app/lumiere-diary/)**

[![Screenshot of the live site](docs/screenshot.jpg)](https://sumitdendage-projects.netlify.app/lumiere-diary/)
<!-- live:end -->

![HTML5](https://img.shields.io/badge/HTML5-single%20file-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)

## Features

| Section | What it does |
|---|---|
| **Today** | Dashboard with a live clock, rotating quote, writing streak, quick-write box and badges |
| **Journal** | Dated entries with a mood (happy, grateful, excited, calm, anxious, sad, neutral, inspired) |
| **Statistics** | Mood and writing charts plus an activity heat-map (Chart.js) |
| **Future Dreams** | Goals with a status you can cycle through |
| **Improve** | Things to work on, marked resolved when done |
| **Growth** | Milestones and progress notes |
| **Lessons** | Lessons learned |
| **Do's & Don'ts** | Personal rules you can toggle on and off |
| **Calendar** | Month view of entries; click a day to open it |

Also: global search, settings (name and PIN), and a one-click **JSON export** for backups.

## Use it

Use the [live version](https://sumitdendage-projects.netlify.app/lumiere-diary/), or download the repository and open `index.html` in any modern browser (the chart library is in `vendor/`, so it works offline). The default PIN is **1234**; change it under Settings.

Because data lives in the browser's local storage, it stays on your device. Export regularly if you switch browsers or clear site data.

## Tech

Plain HTML, CSS and JavaScript in one file (~90 KB), Chart.js from a CDN and Google Fonts (Cormorant Garamond, DM Sans). No build step, no dependencies to install.

## Author

**Sumit Dendage** · [GitHub](https://github.com/SumitDendage) · [LinkedIn](https://www.linkedin.com/in/sumit-dendage-636a50201) · [Medium](https://dendagesumitbalkrishna123.medium.com)
