 <div align="center">

<img src="banner.svg" alt="DropZone — Linux Network Visualization by Zuhaib Hassan Malik" width="100%">

# DROPZONE

### SEE WHERE YOUR COMPUTER COMMUNICATES.

**A real-time network connection visualizer for Linux.**

<img src="https://img.shields.io/badge/VERSION-2.1.0-c4001d?style=for-the-badge" alt="Version">
<img src="https://img.shields.io/badge/PLATFORM-LINUX-111111?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
<img src="https://img.shields.io/badge/PYTHON-3.9%2B-111111?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/ORIGIN-KASHMIR-8a0303?style=for-the-badge" alt="Made in Kashmir">

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Screenshots](#-screenshots) • [Developer](#-developer)

---

</div>

## ◈ Overview

**DropZone** is a Linux-based network monitoring and geographical visualization tool created by **Zuhaib Hassan Malik (CyberNetX)**.

It provides a visual perspective on how your computer communicates with the internet.

Instead of simply displaying IP addresses, ports, and connection logs, DropZone transforms network activity into an interactive geographical experience.

Watch your computer's network connections appear on a live world map, explore estimated server locations, identify communicating applications, and observe measured TCP traffic activity.

Whether you're browsing websites, using development environments, connecting to APIs, or communicating with remote services, DropZone helps you understand where your computer is communicating.

> Your computer communicates with servers every second. DropZone helps you see where.

## ◈ Screenshots

<div align="center">

### DARK INTERFACE

<img src="dark.png" alt="DropZone Dark Interface" width="100%">

### LIGHT INTERFACE

<img src="light.png" alt="DropZone Light Interface" width="100%">

</div>

*Screenshots demonstrate the interface using sample data.*

## ✦ Features

| Feature | Description |
|---|---|
| 🌍 Interactive World Map | Visualize remote server locations geographically. |
| 🔴 Live Connections | Observe active network connections from your device. |
| ⚡ Traffic Visualization | Animated connection lines and moving indicators for measured TCP traffic. |
| 📍 Server Geolocation | View estimated country, region, and city information where available. |
| 📦 Application Monitoring | Identify applications communicating over the network. |
| 🔎 Smart Filtering | Filter connections by application, protocol, address, or city. |
| 🧊 Liquid Glass UI | Modern interface with dark and light themes. |
| 📊 Session History | Review recorded connection activity. |
| 📁 CSV Export | Export session information for further analysis. |
| 🔒 Privacy Focus | Offline IP geolocation lookup without packet-content inspection or analytics. |

## ◈ Installation

DropZone supports Debian-based Linux distributions.

**Supported platforms include:**
- Kali Linux
- Ubuntu
- Linux Mint
- Debian
- Other compatible Debian-based distributions

### 1. Download

Download the latest `.deb` package from the [GitHub Releases](../../releases/latest) page.

### 2. Install

Open your terminal:

```bash
cd ~/Downloads
sudo apt update
sudo apt install ./dropzone_2.1.0_all.deb
```

### 3. Launch

Start DropZone from your application menu or terminal:

```bash
dropzone
```

## ◈ Usage

DropZone provides multiple launch options.

| Command | Description |
|---|---|
| `dropzone` | Launch the desktop application. |
| `dropzone --browser` | Launch through your web browser. |
| `dropzone --no-open` | Start the local server without automatically opening a browser. |
| `sudo apt remove dropzone` | Uninstall DropZone. |

Run DropZone as your normal Linux user, not with `sudo`.

On first launch, select **Set Origin** and configure your location.

### Optional Firefox Integration

To enable website names in Firefox:

1. Open `about:debugging#/runtime/this-firefox`.
2. Select **Load Temporary Add-on**.
3. Select:

```text
/usr/share/dropzone/firefox/manifest.json
```

## ◈ How It Works

DropZone observes network connection information available on your Linux system and presents it through a graphical interface.

Its visualization combines:

- Local application and connection information.
- Remote IP addresses and connection details.
- Geographical IP lookup information.
- TCP traffic measurements where available.
- Graphical representations of network communication.

### Important Technical Notes

DropZone's geographical visualization represents estimated IP-based locations, not the physical location of a server with guaranteed precision.

- VPNs, proxies, and CDNs can affect displayed locations.
- Map lines represent visual connections, not actual traceroute paths.
- UDP connections do not provide the same traffic-speed measurements as TCP.
- Very short-lived connections may not always be captured.
- Application identification depends on available system-level connection information.

## ◈ Privacy & Security

DropZone is designed to provide network visibility while respecting user privacy.

- Does not inspect packet contents.
- Does not require centralized analytics.
- Uses offline IP geolocation lookup.
- Runs locally on your Linux system.

Always review the source code and permissions before running software on your system.

## ◈ About the Developer

<div align="center">

### ZUHAIB HASSAN MALIK

**CYBERNETX**

Cybersecurity Student · Linux Developer · Independent Software Developer

</div>

DropZone is conceptualized and developed by **Zuhaib Hassan Malik**, known online as **CyberNetX**, a cybersecurity enthusiast from Kashmir, India.

His interests include Linux development, network security, web application security, digital privacy, penetration testing, and building practical cybersecurity tools.

Through independent projects and experimentation, he aims to make complex technical concepts more accessible through useful software and interactive experiences.

**Other projects:**
- PortStory
- GlassStack
- PanicLock

## ◈ Credits & Acknowledgements

- Original project concept and development: **Zuhaib Hassan Malik (CyberNetX)**.
- Based on GhostWire.
- IP Geolocation data by [DB-IP](https://db-ip.com/) — CC BY 4.0.
- Geographical map outlines from [Natural Earth](https://www.naturalearthdata.com/) — Public Domain.

## ◈ License

Please refer to the repository's LICENSE file for licensing terms.

---

<div align="center">

<img src="logo.png" alt="CyberNetX Logo" width="100">

### DROPZONE

**SEE WHERE YOUR COMPUTER COMMUNICATES.**

Built with curiosity. Developed in Kashmir.

**Developed by [Zuhaib Hassan Malik](https://github.com/YOUR_GITHUB_USERNAME)**

[⭐ Star this repository](../../stargazers) · [🐛 Report an issue](../../issues) · [⬇ Download](../../releases)

<sub>© 2026 Zuhaib Hassan Malik · CyberNetX. All rights reserved.</sub>

</div>
