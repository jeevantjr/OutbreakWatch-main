# 🦠 OutbreakWatch — Community Health Early Warning System

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-005fa3?style=flat-square&logo=github)](https://jeevantjr.github.io/OutbreakWatch/index.html)
[![PWA Ready](https://img.shields.io/badge/PWA-Offline%20Ready-1a8a4e?style=flat-square&logo=googlechrome)](https://web.dev/progressive-web-apps/)
[![License: MIT](https://img.shields.io/badge/License-MIT-e67e22?style=flat-square)](LICENSE)
[![Made in Sri Lanka](https://img.shields.io/badge/Made%20in-Sri%20Lanka%20🇱🇰-8B0000?style=flat-square)](https://drjeevaraj.com)
[![Developer](https://img.shields.io/badge/Developer-Dr.%20T.%20Jeevaraj-0077cc?style=flat-square)](https://drjeevaraj.com)
[![HeroX Challenge](https://img.shields.io/badge/HeroX-Viral%20Vigilance%20Challenge-c0392b?style=flat-square)](https://www.herox.com/)

A **mobile-first Progressive Web App (PWA)** for community-level disease surveillance and outbreak early warning — built for frontline health workers and communities in low-resource settings. Offline-capable, zero-cost, and deployable in minutes.

> Submitted to the **HeroX Viral Vigilance: Next-Gen Outbreak Response** innovation challenge, and part of a broader portfolio of digital public health tools developed from clinical practice in Sri Lanka.

---

## 🖼️ Screenshots

| Home | Live Alerts | Analytics Dashboard |
|------|-------------|---------------------|
| Hero landing with stats bar and feature cards | Zone-level alert table with severity scoring | Symptom trends, care-seeking, severity charts |

| Report Form | About | Contact |
|-------------|-------|---------|
| Structured symptom submission form | Project goals and how-it-works | Collaboration and contact panel |

---

## ✨ Features

- **📱 Mobile-first PWA** — installable on any device; works on phones, tablets, and desktops
- **📡 Offline-capable** — Service Worker caching keeps core pages functional without internet
- **🩺 Symptom reporting** — structured field form for health workers and community members
- **🚨 Anomaly detection** — alert scoring by zone with severity tiers (Possible Outbreak · Warning · All Clear)
- **📊 Visual dashboards** — Chart.js-powered charts for symptom frequency, severity, and care-seeking trends
- **🗺️ Zone-level monitoring** — geographic grouping of reports enables localised outbreak identification
- **🔒 Privacy by default** — no personally identifiable information collected
- **🌍 Adaptable** — modify symptom lists and zones for any region without infrastructure changes
- **💰 Zero-cost** — runs entirely on GitHub Pages with no server or backend required
- **♿ Accessible** — ARIA labels, semantic HTML, keyboard navigation, mobile hamburger menu

---

## 🧩 App Structure

| Page | Purpose |
|------|---------|
| `index.html` | Landing page — hero, stats bar, feature cards, how-it-works, CTA |
| `about.html` | Project overview, goals, and design principles |
| `report.html` | Symptom submission form (location, symptoms, severity, case details) |
| `alerts.html` | Live zone-level alert table with severity scoring and filter tabs |
| `analytics.html` | Data dashboard — symptom frequency, care-seeking, severity charts |
| `contact.html` | Developer contact, collaboration inquiries, and project info |

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Charts | [Chart.js](https://www.chartjs.org/) — symptom trends and analytics |
| Typography | [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts |
| PWA | Web App Manifest + Service Worker (cache-first strategy) |
| Hosting | GitHub Pages (static, zero-cost) |
| Data entry | Google Forms (symptom submission integration-ready) |
| Data backend | Google Sheets + Apps Script (JSON API, optional) |

---

## 🔄 How It Works

```
Community Member / Health Worker
        │
        ▼
  📋 Submit Symptoms
  (report.html form)
        │
        ▼
  📦 Data Aggregated
  (by zone, symptom, date)
        │
        ▼
  🔍 Patterns Detected
  (alert threshold scoring)
        │
        ▼
  🚨 Alerts Issued
  (alerts.html + analytics.html)
        │
        ▼
  🏥 Rapid Response Guided
  (decision-makers see live dashboard)
```

Alert severity tiers:
- 🔴 **Possible Outbreak** — score ≥ 70, multiple fever/rash cases, high case count
- 🟠 **Warning** — score 30–69, elevated symptoms, needs monitoring
- 🟢 **All Clear** — score < 30, no active concern

---

## 🚀 Getting Started

### View Live
```
https://jeevantjr.github.io/OutbreakWatch/index.html
```

### Run Locally

```bash
git clone https://github.com/drjeevaraj/OutbreakWatch.git
cd OutbreakWatch

# Serve with any static server:
npx serve .
# or
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

> **Note:** Service Workers require HTTPS or localhost. GitHub Pages provides HTTPS automatically.

### Install as PWA

Visit the live URL and tap **"Install App"** when prompted, or use the browser's "Add to Home Screen" option. Works on Android Chrome and iOS Safari.

---

## 📂 Repository Structure

```
OutbreakWatch/
├── index.html          # Landing page
├── about.html          # Project overview
├── report.html         # Symptom submission form
├── alerts.html         # Zone alert table
├── analytics.html      # Data dashboard
├── contact.html        # Contact & collaboration
├── manifest.json       # PWA manifest
├── service-worker.js   # Offline caching
├── images/
│   └── aaa.png         # App icon
└── README.md
```

---

## 🌏 Context & Motivation

In rural and low-resource health settings — including many parts of Sri Lanka and the broader South Asian region — formal outbreak surveillance systems are slow, paper-based, or entirely absent. By the time a cluster is officially reported, an outbreak may already be spreading through communities with limited healthcare access.

OutbreakWatch was developed from first-hand clinical experience working in such settings: as a GP in Trincomalee, as Medical Officer In Charge of a divisional hospital under a World Bank primary care strengthening programme, and as an MSc Biomedical Informatics trainee building health information systems for the Sri Lankan Ministry of Health.

The goal is simple: give frontline health workers a tool that works offline, costs nothing to run, and takes minutes to deploy.

---

## 👨‍⚕️ Developer

<table>
  <tr>
    <td valign="top" width="160">
      <a href="https://drjeevaraj.com">
        <img src="https://drjeevaraj.com/T. Jeevaraj.jpg" width="140" alt="Dr. T. Jeevaraj" style="border-radius:8px;" />
      </a>
    </td>
    <td valign="top">
      <h3>Dr. Thangarasa Jeevaraaj</h3>
      <p>
        <strong>MBBS · MCGP · MSc Biomedical Informatics</strong><br />
        MD Trainee, Health Informatics — PGIM, University of Colombo<br />
        General Practitioner · Health Informatician · Author · Sri Lanka
      </p>
      <p>
        I build digital health tools designed for the communities and settings where they are actually needed — offline-first, zero-cost, field-ready. OutbreakWatch is part of a portfolio of 8 digital health projects developed alongside 20+ years of clinical and public health practice in Sri Lanka.
      </p>
      <p>
        🌐 <a href="https://drjeevaraj.com">drjeevaraj.com</a> &nbsp;·&nbsp;
        📄 <a href="https://drjeevaraj.com/cv.html">Full CV</a> &nbsp;·&nbsp;
        💻 <a href="https://drjeevaraj.com/dev.html">Dev Portfolio</a><br />
        🔗 <a href="https://www.linkedin.com/in/geevanathy/">LinkedIn</a> &nbsp;·&nbsp;
        🐦 <a href="https://x.com/drjeevaraj">X / Twitter</a> &nbsp;·&nbsp;
        📧 <a href="mailto:tjeevaraj78@gmail.com">tjeevaraj78@gmail.com</a>
      </p>
      <p>
        📚 Author of <a href="https://www.amazon.com/dp/B0H333G41P"><em>Are You Still Human?</em></a> (Kindle, 2026) — a literary nonfiction work on AI and human relationships.
      </p>
    </td>
  </tr>
</table>

### Other Digital Health Projects

| Project | Description | Stack |
|---------|-------------|-------|
| [FloodTrackerApp](https://drjeevaraj.com/dev.html) | Mobile-first field tool for flood and disaster response — offline PWA | HTML · JS · Leaflet |
| [District Health Stats PWA](https://drjeevaraj.com/dev.html) | Offline health statistics visualiser for district-level data | JS · D3.js |
| [Welfare Centre Dashboard](https://drjeevaraj.com/dev.html) | Displaced-population tracking during disaster events | React · Firebase |
| [Cancer Early Detection Centre](https://drjeevaraj.com/dev.html) | Patient registration and screening workflow system | Vue.js · REST API |
| [Health Fleet Manager](https://drjeevaraj.com/dev.html) | Vehicle management for public health field operations | PHP · Laravel |

Full portfolio: [drjeevaraj.com/dev.html](https://drjeevaraj.com/dev.html)

---

## 🏆 Challenge Submission

This project was submitted to the **[HeroX Viral Vigilance: Next-Gen Outbreak Response](https://www.herox.com/)** innovation challenge — showcasing how lightweight, open-source, offline-capable technology can close the gap in disease surveillance for under-resourced communities.

---

## 📜 License

Released under the [MIT License](LICENSE). Free to use, adapt, and redistribute for public health and humanitarian purposes. Attribution appreciated.

---

## 🙏 Acknowledgements

- [Chart.js](https://www.chartjs.org/) — data visualisation
- [Google Fonts — Inter](https://fonts.google.com/specimen/Inter)
- [GitHub Pages](https://pages.github.com/) — free static hosting
- [HeroX](https://www.herox.com/) — Viral Vigilance challenge platform
- The frontline health workers of Sri Lanka who inspired this work

---

<p align="center">
  Community-powered outbreak detection. No server. No cost. No barrier.<br />
  <a href="https://drjeevaraj.com">drjeevaraj.com</a> · Sri Lanka · 2026
</p>
