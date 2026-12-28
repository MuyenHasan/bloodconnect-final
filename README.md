# BloodConnect

A responsive front-end prototype for a blood donor and blood request platform. It shows the screens and interactions a donor, a patient's family and an admin would use. It was built with plain HTML, CSS and JavaScript.

> **Project status:** front-end prototype. All donors, requests and statistics are sample data written into the pages. There is no backend or database yet, so searching, submitting a request and saving a profile only show messages and do not store or send anything.

Live demo: https://muyenhasan.github.io/bloodconnect-final/

## Pages
| Page | Purpose |
|---|---|
| `index.html` | Landing page with a call to action, emergency requests, donation stats and partner hospitals |
| `find-donor.html` | Search and filter donors by blood type and location, contact or call a donor |
| `request-blood.html` | Form to request blood |
| `dashboard.html` | Donor dashboard: profile, stats, incoming requests, donation history, notifications |
| `admin.html` | Admin panel with tabs for users, blood requests, partner hospitals and charts |
| `about.html` | Blood compatibility chart and FAQs |

## Interface features
- Light and dark theme toggle, remembers your choice and follows your system setting by default
- Toast notifications and a modal window for contacting a donor
- Tabs, filter pills and accept/decline buttons on request tables
- Animated statistics counters
- Responsive layout shared across all pages through one stylesheet (`styles.css`) and one script (`script.js`)

## Tech stack
- HTML5, CSS3, vanilla JavaScript (no frameworks or build step)
- GitHub Actions workflow (`.github/workflows/static.yml`) that deploys the site to GitHub Pages on every push to `main`

## Run locally
No installation is needed. Download or clone the repository and open `index.html` in a browser.

```bash
git clone https://github.com/MuyenHasan/bloodconnect-final.git
cd bloodconnect-final
# open index.html in your browser
```

## What is not built yet
- A backend and database for real donor and request data
- Working search, filtering and sorting
- User accounts and login
- Sending real contact requests to donors

## Author
Md Muyen Hasan Parvez, CSE student at Gono Bishwabidyalay.
GitHub: [MuyenHasan](https://github.com/MuyenHasan)
