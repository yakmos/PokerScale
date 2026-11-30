# PokerScale Pro

A smart poker-chip scale plus a web app for tracking home-game results.

The device weighs a player's chip stack, detects chip colors, and sends the count to the web tracker. The tracker keeps the balance for each player and each game night.

## Hardware

- **MCU:** ESP32-C3
- **Color detection:** TCS34725 RGB color sensor
- **Weighing:** load cell
- **Data flow:** scale → ESP32-C3 → batch link → web tracker → Firebase

## Web Tracker

- Create a group or join an existing one, with multi-group support
- Regular and guest players
- Session history with profit and loss for every game night
- Running balance per player, charts (Chart.js) and a leaderboard
- CSV export
- Installable as a PWA

**Stack:** HTML, CSS, JavaScript, Firebase Firestore, Cloudflare Workers

**Live:** [poker.yakir-mos.workers.dev](https://poker.yakir-mos.workers.dev)

> The firmware is not published in this repository.
