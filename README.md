&#x20;\<div align="center">

\<img src="banner.svg" alt="DropZone by Zuhaib Hassan Malik" width="100%">

# DROPZONE

### SEE WHERE YOUR COMPUTER COMMUNICATES.

**Real-time network connection visualization for Linux.**

\<br>

\<img src="[https://img.shields.io/badge/VERSION-2.1.0-c4001d?style=for-the-badge](https://img.shields.io/badge/VERSION-2.1.0-c4001d?style=for-the-badge)" alt="Version 2.1.0"> \<img src="[https://img.shields.io/badge/PLATFORM-LINUX-171717?style=for-the-badge&logo=linux&logoColor=white](https://img.shields.io/badge/PLATFORM-LINUX-171717?style=for-the-badge\&logo=linux\&logoColor=white)" alt="Linux"> \<img src="[https://img.shields.io/badge/PYTHON-3.9%2B-171717?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/PYTHON-3.9%2B-171717?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python"> \<img src="[https://img.shields.io/badge/MADE_IN-KASHMIR-8a0303?style=for-the-badge](https://img.shields.io/badge/MADE_IN-KASHMIR-8a0303?style=for-the-badge)" alt="Made in Kashmir">

\<br>\<br>

[Explore Features](#-features) · [Installation](#-installation) · [Screenshots](#-screenshots) · [Developer](#-developer)

\<br>


\


\</div>

---

## ◈ ABOUT DROPZONE

**DropZone** is a Linux-based network monitoring and geographical visualization tool developed by **Zuhaib Hassan Malik**, known online as **CyberNetX**.

Your computer communicates with remote servers constantly — when browsing websites, using applications, accessing APIs, or connecting to online services.

But where are those connections actually going?

DropZone brings that activity to life through an interactive world map, transforming network connection information into a visual experience.

Explore which applications are communicating, discover estimated geographical server locations, and observe network connections between your device and remote destinations.

Instead of simply reading connection logs and IP addresses, **see where your computer communicates.**

\<div align="center">

**YOUR NETWORK. YOUR CONNECTIONS. VISUALIZED.**

\</div>

---

## ◈ SCREENSHOTS

\<div align="center">

### DARK MODE

\<img src="dark.png" alt="DropZone — Dark Interface" width="100%">

\<br>

### LIGHT MODE

\<img src="light.png" alt="DropZone — Light Interface" width="100%">

\</div>

\<sub>Note: Screenshots may contain sample or demonstration data.\</sub>

---

## ✦ FEATURES

| Feature                       | Description                                                                          |
| :---------------------------- | :----------------------------------------------------------------------------------- |
| 🌍 Interactive World Map      | Explore geographical destinations of network connections.                            |
| 🔴 Live Connection Monitoring | Observe active connections originating from your device.                             |
| ⚡ Traffic Visualization       | Animated connection paths and moving indicators for measured TCP traffic.            |
| 📍 IP Geolocation             | View estimated server locations, including country, region and city where available. |
| 📦 Application Monitoring     | Identify applications communicating over the network.                                |
| 🔎 Advanced Filtering         | Filter by application, protocol, IP address and city.                                |
| 🧊 Liquid Glass Interface     | Modern visual experience with dark and light themes.                                 |
| 📊 Session History            | Review previously recorded connection activity.                                      |
| 📁 CSV Export                 | Export session information for further analysis.                                     |
| 🔒 Privacy Focused            | Offline IP geolocation lookup without packet-content inspection or analytics.        |

---

## ◈ INSTALLATION

DropZone is designed for Debian-based Linux distributions.

**Supported distributions**

- Kali Linux
- Debian
- Ubuntu
- Linux Mint
- Other compatible Debian-based distributions

### 01 — Download

Get the latest installation package from:

[**Download DropZone — Latest Release**](../../releases/latest)

### 02 — Install

Open your terminal and navigate to your Downloads directory:

```bash
cd ~/Downloads
sudo apt update
sudo apt install ./dropzone_2.1.0_all.deb
```

### 03 — Launch

Launch DropZone from your application menu or execute:

```bash
dropzone
```

---

## ◈ USAGE

DropZone provides different launch options depending on your workflow.

| Command                    | Description                                                     |
| :------------------------- | :-------------------------------------------------------------- |
| `dropzone`                 | Launch the desktop application.                                 |
| `dropzone --browser`       | Open DropZone through your browser.                             |
| `dropzone --no-open`       | Start the local server without opening a browser automatically. |
| `sudo apt remove dropzone` | Remove DropZone from your system.                               |

**First-time setup:** Launch DropZone, select `Set Origin`, and configure your location.

Run DropZone as your normal Linux user rather than using `sudo`.

### OPTIONAL FIREFOX INTEGRATION

To enable website-name identification in Firefox:

1. Open `about:debugging#/runtime/this-firefox`.
2. Select **Load Temporary Add-on**.
3. Select the following manifest:

```text
/usr/share/dropzone/firefox/manifest.json
```

---

## ◈ HOW DROPZONE WORKS

DropZone collects available network connection information from your Linux system and presents it through an interactive visualization.

Its graphical representation combines:

- Local application and connection information.
- Remote IP addresses and connection details.
- IP-based geographical lookup.
- Available TCP traffic measurements.
- Visual connection paths between your device and remote destinations.

### IMPORTANT: LOCATION ACCURACY

Network geolocation should not be confused with exact physical server tracking.

- IP-based locations are estimates.
- VPNs, proxies and CDNs may influence displayed locations.
- Visual map lines are representations, not actual traceroute paths.
- UDP traffic does not provide the same traffic-speed measurements as TCP.
- Very short-lived connections may not always be captured.

---

## ◈ PRIVACY & SECURITY

DropZone is designed around local network visibility.

- No packet-content inspection.
- No centralized analytics requirement.
- Offline IP geolocation lookup.
- Local application-based network visibility.

DropZone is intended for monitoring your own system and understanding its network communications.

---

## ◈ ABOUT THE DEVELOPER

\<div align="center">

\<img src="logo.png" alt="CyberNetX Logo" width="130">

# ZUHAIB HASSAN MALIK

### CYBERNETX

**Cybersecurity Enthusiast · Independent Developer · Security Researcher**

*Kashmir, India*

\</div>

**Zuhaib Hassan Malik**, recognized online as **CyberNetX**, is a cybersecurity enthusiast from Kashmir, India, interested in understanding how technology, networks and digital systems work.

His interests include:

- Web application security.
- Network security and analysis.
- Penetration testing and ethical hacking.
- Digital privacy and security awareness.
- Cybersecurity research and experimentation.
- Building practical cybersecurity utilities.

DropZone is one of his independent projects, created to make network communication easier to observe and understand through an interactive visual experience.

**Other projects:** PortStory · GlassStack · PanicLock

---

## ☕ SUPPORT THE DEVELOPER

\<div align="center">

### LIKE USING DROPZONE?

Independent projects grow with community support.

If DropZone has been useful to you, consider supporting its continued development.

\<br>

\<a href="[https://razorpay.me/@cybernetxe](https://razorpay.me/@cybernetxe)">
\<img src="[https://img.shields.io/badge/%E2%98%95%20BUY%20ME%20A%20COFFEE-SUPPORT%20DEVELOPMENT-FFD43B?style=for-the-badge&logoColor=111111](https://img.shields.io/badge/%E2%98%95%20BUY%20ME%20A%20COFFEE-SUPPORT%20DEVELOPMENT-FFD43B?style=for-the-badge\&logoColor=111111)" alt="Buy Me a Coffee — Support Development">
\</a>

\<br>\<br>

**Your support helps independent developers build more useful tools.**

\<sub>Powered by Razorpay · Secure payment through Razorpay's hosted payment page.\</sub>

\</div>

---

## ◈ CREDITS & ACKNOWLEDGEMENTS

- **Project Creator:** Zuhaib Hassan Malik (CyberNetX).
- **Original project basis:** GhostWire.
- **IP Geolocation:** [DB-IP](https://db-ip.com/) — CC BY 4.0.
- **Geographical Data:** [Natural Earth](https://www.naturalearthdata.com/) — Public Domain.

Please refer to the original project and applicable third-party licenses for their respective attribution requirements.

---

## ◈ LICENSE

Refer to the repository's `LICENSE` file for licensing and distribution terms.

---

\<div align="center">

\<img src="logo.png" alt="CyberNetX" width="85">

# DROPZONE

**SEE WHERE YOUR COMPUTER COMMUNICATES.**

Built with curiosity. Developed in Kashmir.

### CREATED BY ZUHAIB HASSAN MALIK

**CYBERNETX**

\<br>

[⭐ STAR PROJECT](../../stargazers) · [⬇ DOWNLOAD](../../releases/latest) · [🐛 REPORT ISSUE](../../issues)

\<br>

\<sub>© 2026 Zuhaib Hassan Malik · CyberNetX\</sub>

\</div>
