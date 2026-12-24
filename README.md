<p align="center"><img src="docs/banner.svg" alt="Dropzone, a Linux network connection map by Zuhaib Hassan Malik (CyberNetX)" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/version-2.1.0-c4001d?style=for-the-badge" alt="Version 2.1.0">
<img src="https://img.shields.io/badge/platform-Linux-111111?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
<img src="https://img.shields.io/badge/python-3.9%2B-111111?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9+">
<img src="https://img.shields.io/badge/made%20in-Kashmir-8a0303?style=for-the-badge" alt="Made in Kashmir">
</p>

# Dropzone: Linux network monitor with a live world map

**Dropzone** is a cybersecurity and privacy tool by **Zuhaib Hassan Malik** (**CyberNetX**). It shows which apps on your Linux computer are connected to the internet and where those servers are estimated to be.

<p align="center"><a href="#-install">Install</a> • <a href="#-run">Run</a> • <a href="#-features">Features</a> • <a href="#-about-the-developer">Developer</a></p>

![Dropzone dark theme, shown with sample data](docs/dark.png)

<details><summary><b>Light theme</b></summary><br>

![Dropzone light theme, shown with sample data](docs/light.png)
</details>

*Screenshots use sample data.*

## ✦ Features

- 🩸 Glowing connection lines, with moving dots for measured TCP traffic (sent and received)
- 🧊 Liquid glass interface in black or white
- 🔍 Search and filter by app, protocol, address or city
- 📁 Session history and CSV export
- 🔒 Offline IP location lookup, with no packet content inspection or analytics

## ⬇ Install

For Debian, Ubuntu, Kali, Linux Mint and other Debian-based desktops.

1. **[Download the latest .deb from Releases](../../releases/latest)**
2. Open a terminal and run:

```bash
cd ~/Downloads
sudo apt update
sudo apt install ./dropzone_2.1.0_all.deb
```

## ▶ Run

Open **Dropzone** from your app menu, or use a terminal. Run it as your normal user, without `sudo`.

| Command | What it does |
|---|---|
| `dropzone` | Opens the desktop window |
| `dropzone --browser` | Opens in your web browser |
| `dropzone --no-open` | Starts the local server and prints its private address |
| `sudo apt remove dropzone` | Uninstalls |

Press `Ctrl+C` to stop it in browser mode. On first start, click **Set origin** and pick your location.

### Optional: website names in Firefox

Open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on**, and select `/usr/share/dropzone/firefox/manifest.json`.

## ⚠ What the map can and cannot tell you

Locations are estimates from IP addresses. A VPN, CDN or proxy may be what you see. Lines are not the real network route. UDP traffic has no speed reading, and very short connections can be missed.

## 👤 About the developer

**Zuhaib Hassan Malik** is a cybersecurity student from **Kashmir** and the creator of **CyberNetX**. He shares practical lessons in network security, web security and digital privacy, practices on TryHackMe and Hack The Box, and reports reaching the top 2% globally on TryHackMe.

Other projects: **PortStory**, **GlassStack** and **PanicLock**.

## 📜 Credits

- Based on GhostWire
- [IP Geolocation by DB-IP](https://db-ip.com/), CC BY 4.0
- Land outlines from [Natural Earth](https://www.naturalearthdata.com/), public domain

---

<p align="center">⭐ Star this repo if Dropzone helped you<br><sub>Dropzone by Zuhaib Hassan Malik | CyberNetX | Kashmir</sub></p>
