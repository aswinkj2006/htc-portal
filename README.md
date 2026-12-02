<p align="center">
  <img src="assets/readme/hero.svg" alt="HTC Portal — Hunt the Code Event Briefing &amp; Mission Hub" width="100%" />
</p>

<p align="center">
  <strong>Tactical event briefing portal for Hunt the Code, built with React 19, Vite 7, and custom circuit-themed CSS.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white" alt="Vite 7" />
  <a href="https://htc-portal.vercel.app/"><img src="https://img.shields.io/badge/Live-Vercel-000000?logo=vercel" alt="Live Site" /></a>
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/htc-portal" alt="Last Commit" />
</p>

---

## Overview

**HTC Portal** is the landing and mission-briefing web application for the **Hunt the Code** debugging competition (alongside [htc_ide](https://github.com/aswinkj2006/htc_ide) and [riddle_generator](https://github.com/aswinkj2006/riddle_generator)). It presents competition intelligence, engagement rules, mission flow, and a hidden-phase reveal over an animated circuit backdrop.

> **Live Site:** [htc-portal.vercel.app](https://htc-portal.vercel.app/)

## Features

- **Modular Briefing Sections**: `CommandHeader`, `TacticalIntel`, `EngagementRules`, `MissionFlow`, and `HiddenPhase`.
- **Circuit Backdrop (`CircuitBackground.jsx`)**: Custom CSS-animated circuit board background.
- **Fast Vite Build**: React 19 + Lucide React icons with zero heavy UI dependencies.

## Getting Started

```bash
git clone https://github.com/aswinkj2006/htc-portal.git
cd htc-portal
npm install
npm run dev
```

Build for production:

```bash
npm run build
```

## Project Structure

```text
├── assets/readme/       # README hero SVG
├── src/
│   ├── components/      # CommandHeader, TacticalIntel, EngagementRules, MissionFlow, HiddenPhase, CircuitBackground
│   ├── App.jsx          # Main portal layout
│   └── main.jsx         # React entry point
└── package.json         # Dependencies & Vite scripts
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
