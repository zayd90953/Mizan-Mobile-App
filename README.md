<div align="center">

# ⚖️ Mizan — ميزان

**A private, mobile-first daily balance tracker for good deeds, sins and wasted time.**

[**Open the app →**](https://zayd90953.github.io/Mizan-Mobile-App/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-4.4.1-FF6384?logo=chartdotjs&logoColor=white)

</div>

## About

*Mizan* means “balance” or “scale” in Arabic. The app is a simple tool for daily self-accountability: log what you did, give it a weight, and see how your days add up.

The points are a personal aid for reflection. They are not a measure of actual reward or sin, which only Allah knows.

## Screenshots

| Today | Log a deed | Stats |
|:---:|:---:|:---:|
| <img src="screenshots/today.png" width="250" alt="Today screen with daily balance, 7-day chart and log"> | <img src="screenshots/log-deed.png" width="250" alt="Bottom sheet for logging a good deed"> | <img src="screenshots/stats.png" width="250" alt="Stats screen with totals and 30-day chart"> |

<sub>Screenshots show sample data.</sub>

## Features

- **Two-tap logging:** pick a category and confirm.
- **Weighted entries:** each category has a default weight from 1 to 5 with a short reason, and you can adjust it.
- **Optional notes** on any entry.
- **Daily balance** with a 7-day chart.
- **Overview:** all-time score, best day, entry counts, 30-day chart and full history.
- **Local storage:** entries stay in your browser. There is no account or backend.

## Categories

| Weight | Good deeds | Sins / waste |
|:---:|---|---|
| 5 | Salah (on time), Fasting | Missed Salah |
| 4 | Quran, Charity | Haram content, Backbiting |
| 3 | Helped someone | Anger acted on, Bad thought acted on, Lie, Wasted time (1hr+) |
| 2 | Dhikr, Istighfar, Dua, Other good | Phone/mindless scroll, Missed Quran, Other sin |
| 1 | Good intention | — |

## Add to your home screen

Open the [live app](https://zayd90953.github.io/Mizan-Mobile-App/), then:

- **Android (Chrome):** menu ⋮ → *Add to Home screen*
- **iPhone (Safari):** Share → *Add to Home Screen*

## Run locally

No build step or package installation is needed.

```bash
git clone https://github.com/zayd90953/Mizan-Mobile-App.git
cd Mizan-Mobile-App
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project structure

```
├── index.html      # Markup, styles and app logic
├── manifest.json   # Web app manifest
└── screenshots/    # README images
```

## Data and limitations

- Entries are saved under the `mizan_entries` key in `localStorage`. Clearing site data deletes them.
- There is no sync, export or backup yet.
- There is no service worker, so offline use is not supported. Chart.js and fonts load from CDNs.

## Author

[@zayd90953](https://github.com/zayd90953)
