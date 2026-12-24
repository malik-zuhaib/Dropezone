 <div align="center">

<img src="./banner.svg" alt="DropZone by Zuhaib Hassan Malik" width="100%">

# DROPZONE

### SEE WHERE YOUR COMPUTER COMMUNICATES.

**Real-time network connection visualization for Linux.**

<img src="https://img.shields.io/badge/VERSION-2.1.0-c4001d?style=for-the-badge" alt="Version 2.1.0">
<img src="https://img.shields.io/badge/PLATFORM-LINUX-171717?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
<img src="https://img.shields.io/badge/PYTHON-3.9%2B-171717?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/MADE_IN-KASHMIR-8a0303?style=for-the-badge" alt="Made in Kashmir">

<br><br>

[Features](#features) · [Installation](#installation) · [Screenshots](#screenshots) · [Developer](#developer)

</div>

---

## ABOUT DROPZONE

**DropZone** is a Linux-based network monitoring and geographical visualization tool developed by **Zuhaib Hassan Malik (CyberNetX)**.

Discover where your computer communicates across the internet. DropZone visually represents network connections from your device to remote servers, displaying estimated geographical destinations, application information, and communication activity through an interactive world map.

Turn complex network information into an intuitive visual experience.

**Your computer communicates. Now you can see where.**

---

## SCREENSHOTS

<div align="center">

**DARK INTERFACE**

<img src="./dark.png" alt="DropZone Dark Interface" width="100%">

<br>

**LIGHT INTERFACE**

<img src="./light.png" alt="DropZone Light Interface" width="100%">

</div>

---

## FEATURES

- 🌍 Interactive geographical network map.
- 🔴 Live network connection monitoring.
- ⚡ Animated visualization of measured TCP traffic.
- 📍 Estimated server locations and IP geolocation.
- 📦 Application-level connection information.
- 🔎 Filtering by application, protocol, IP and city.
- 🧊 Premium Liquid Glass interface.
- 🌗 Dark and light themes.
- 📊 Session history.
- 📁 CSV export.
- 🔒 Privacy-focused local monitoring.

---

## INSTALLATION

Designed for Debian-based Linux distributions, including Kali Linux, Ubuntu, Debian and Linux Mint.

### Download

[**Download the latest DropZone release**](../../releases/latest)

### Install

```bash
cd ~/Downloads
sudo apt update
sudo apt install ./dropzone_2.1.0_all.deb
```

### Launch

```bash
dropzone
```

### Available commands

| Command | Description |
|---|---|
| `dropzone` | Launch desktop application |
| `dropzone --browser` | Launch browser interface |
| `dropzone --no-open` | Start without automatically opening browser |
| `sudo apt remove dropzone` | Uninstall DropZone |

Run DropZone as your normal Linux user, without `sudo`.

---

## HOW IT WORKS

DropZone collects available network connection information from your Linux system and presents it through a graphical geographical interface.

It combines local connection information, remote IP addresses, geolocation data and available TCP traffic measurements.

### Location accuracy

- IP geolocation provides estimates, not guaranteed physical server locations.
- VPNs, proxies and CDNs can affect geographical results.
- Visual lines are representations, not actual network routes.
- UDP does not provide the same traffic-speed measurements as TCP.
- Very short-lived connections may be missed.

---

## PRIVACY & SECURITY

DropZone focuses on local network visibility.

- No packet-content inspection.
- Offline IP geolocation lookup.
- No centralized analytics requirement.
- Designed for monitoring your own system.

---

## DEVELOPER

<div align="center">

<img src="./logo.png" alt="CyberNetX Logo" width="120">

# ZUHAIB HASSAN MALIK

### CYBERNETX

**Cybersecurity Enthusiast · Independent Developer**

*Kashmir, India*

</div>

**Zuhaib Hassan Malik**, known online as **CyberNetX**, is a cybersecurity enthusiast from Kashmir, India, interested in network security, web application security, penetration testing, ethical hacking and digital privacy.

DropZone is an independent project created to make network communication easier to understand through interactive visualization.

**Other projects:** PortStory · GlassStack · PanicLock

---

## SUPPORT THE DEVELOPER

<div align="center">

### ENJOYING DROPZONE?

Your support helps independent development and encourages the creation of more useful cybersecurity tools.

<br>

<a href="https://razorpay.me/@cybernetxe">
  <img src="https://img.shields.io/badge/%E2%98%95%20BUY%20ME%20A%20COFFEE-SUPPORT%20DEVELOPMENT-FFD43B?style=for-the-badge" alt="Buy Me a Coffee">
</a>

<br><br>

**Thank you for supporting independent software development.**

<sub>Payments securely handled through Razorpay.</sub>

</div>

---

## CREDITS

- Creator: **Zuhaib Hassan Malik (CyberNetX)**.
- Original project basis: GhostWire.
- IP Geolocation: [DB-IP](https://db-ip.com/) — CC BY 4.0.
- Geographical data: [Natural Earth](https://www.naturalearthdata.com/) — Public Domain.

Refer to the original project and applicable third-party licenses for attribution requirements.

---

## LICENSE

See the repository's `LICENSE` file for licensing information.

---

<div align="center">

<img src="./logo.png" alt="CyberNetX" width="75">

### DROPZONE

**SEE WHERE YOUR COMPUTER COMMUNICATES.**

Created by **Zuhaib Hassan Malik**

**CYBERNETX · KASHMIR**

[⭐ Star Repository](../../stargazers) · [⬇ Latest Release](../../releases/latest) · [Report Issue](../../issues)

<sub>© 2026 Zuhaib Hassan Malik</sub>

</div>
