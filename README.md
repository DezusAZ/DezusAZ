<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f3d2e,100:00ff9c&height=200&section=header&text=DZAZ&fontSize=80&fontColor=00ff9c&fontAlignY=35&desc=Hardware%20Hacker%20%E2%80%A2%20Security%20Researcher%20%E2%80%A2%20Firmware%20Dev&descAlignY=58&descSize=18&animation=fadeIn" alt="DZAZ banner" width="100%"/>
</p>

<p align="center">
  <a href="https://dzaz.tech">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=00FF9C&center=true&vCenter=true&width=640&lines=Building+ESP32+firmware+that+sees+the+invisible;BLE+%E2%80%A2+Wi-Fi+%E2%80%A2+LoRa+%E2%80%A2+RF+recon;Cyberdecks%2C+badges+%26+field+tools;Self-hosting+a+full+security+homelab;Hack+the+planet." alt="Typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://dzaz.tech"><img src="https://img.shields.io/badge/Website-dzaz.tech-00ff9c?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Website"/></a>
  <a href="mailto:d_z_az@tuta.io"><img src="https://img.shields.io/badge/Email-d__z__az%40tuta.io-0d1117?style=for-the-badge&logo=tutanota&logoColor=00ff9c" alt="Email"/></a>
  <a href="https://instagram.com/dz_az02"><img src="https://img.shields.io/badge/Instagram-dz__az02-0d1117?style=for-the-badge&logo=instagram&logoColor=00ff9c" alt="Instagram"/></a>
  <img src="https://komarev.com/ghpvc/?username=DezusAZ&style=for-the-badge&color=0f3d2e&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

---

## `$ whoami`

I build **security tools that live on real hardware**: ESP32 firmware that picks up surveillance devices over the air, wireless recon handhelds, cyberdeck ports, and the self-hosted infrastructure that runs it all.

- 🛡️ **Offensive & defensive security.** Network recon, BLE/Wi-Fi analysis, device fingerprinting, and a home lab built for authorized testing.
- 🔌 **Embedded & firmware.** ESP32 / ESP32-S3 / ESP32-C5, PlatformIO, displays, LoRa radios, and custom PCBs and badges.
- 📡 **RF & wireless.** Bluetooth LE, 2.4 GHz, LoRa / Meshtastic (US915), Ubertooth, SDR, ADS-B.
- 🐧 **Linux & self-hosting.** Docker, Tailscale, reverse proxies, and a homelab on a ZimaCube that I run and keep up myself.
- 🤝 **Open to collaborating** on hardware hacking, security tooling, or anything with a radio in it.

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ [secure-share-stack](https://github.com/DezusAZ/secure-share-stack)
A hardened, internet-facing file drop. Pingvin Share sits behind a two-door nginx (every login/admin path 404s to the public), Tailscale Funnel, and iptables jails that cut each container off from the LAN, the tailnet and the host. Ships with a full threat-model doc.

`Docker` `nginx` `Tailscale` `iptables` `Threat model`

</td>
<td width="50%" valign="top">

### 📡 [BLESNc2](https://github.com/DezusAZ/blesnc2)
A zero-install, browser-based command center for the **InfiShark BLEShark Nano** RF multitool. The page speaks the device's binary protocol straight over **Web Serial** — Wi-Fi/BLE scanning, GATT explorer, IR, HID. A byte-for-byte protocol port with a 25-test suite.

`JavaScript` `Web Serial` `BLE` `Wi-Fi` `RF` · **[Live →](https://dzaz.tech/blesnc2/)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🐦 [CrowWatch](https://github.com/DezusAZ/CrowWatch)
Detects surveillance devices on a 4" ESP32-S3 touch panel. Listens on 2.4 GHz for **Flock Safety cameras, body cams, recording glasses, skimmers, AirTags, drones and ALPRs**. I did the port to the 480×480 ST7701 panel and added rotation and a TX self-test.

`C++` `ESP32-S3` `BLE` `Wi-Fi` `Arduino_GFX`

</td>
<td width="50%" valign="top">

### 🛰️ [ragnar-cyberdeck](https://github.com/DezusAZ/ragnar-cyberdeck)
Runs the **Ragnar** autonomous network recon & vuln-scanning toolkit natively on the **Hackberry Pi CM5** cyberdeck, with a full-screen 720×720 touch dashboard and a keyboard-driven control panel.

`Shell` `Python` `Raspberry Pi CM5` `Recon`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 [Browser Leak Test](https://dzaz.tech/leak/)
A live fingerprinting tool: it shows visitors exactly what their browser gives away. The public collector is hardened and runs behind Caddy, and the analytics dashboard stays private and picks out returning visitors.

`JavaScript` `Python` `SQLite` `Caddy` · **[Try it →](https://dzaz.tech/leak/)**

</td>
<td width="50%" valign="top">

### 💥 [Log Smasher](https://github.com/DezusAZ/log-smasher)
Merges a pile of wardriving logs into one **WiGLE-ready CSV**, entirely in the browser. Your location data never touches a server.

`JavaScript` `WASM` `Wardriving` · **[Live demo →](https://dezusaz.github.io/log-smasher/)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🦅 [dnkey_flockyou](https://github.com/DezusAZ/dnkey_flockyou)
A port of the Flock-You surveillance-camera detector to the **DNKey ESP32-S3 badge**. It scans BLE and Wi-Fi and alerts with NeoPixel "eyes" (or a buzzer on the Xiao ESP32-S3).

`C++` `ESP32-S3` `NimBLE` `PlatformIO`

</td>
<td width="50%" valign="top">

### 🌊 [Undertow](https://github.com/DezusAZ/undertow)
A private, **VPN-locked** file-discovery engine: one interface over ~99 indexers, a self-hosted DHT crawler and open-directory crawling, with a fail-closed killswitch and ClamAV scanning.

`Python` `Docker` `WireGuard` `ClamAV`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📟 [isitdefcon](https://github.com/DezusAZ/isitdefcon)
A DEF CON countdown for the **M5Stack CoreS3 SE**: LCD countdown, web UI, Ethernet or Wi-Fi, NTP sync and a live DEF CON news ticker.

`C` `ESP32-S3` `M5Stack` `Node.js`

</td>
<td width="50%" valign="top">

### 🦷 [zaztooth](https://github.com/DezusAZ/zaztooth)
A web front-end for the **Ubertooth One**, so you can run Bluetooth recon from a browser instead of a pile of CLI commands.

`Python` `Ubertooth` `Bluetooth`

</td>
</tr>
</table>

<details>
<summary><b>More builds</b></summary>

- **[muse-gadget-sdk](https://github.com/DezusAZ/muse-gadget-sdk)**: Muse gadget SDK with board support I added for the Wired Hatters **Banshee (ESP32-C5)**.
- **[Baby Radar](https://github.com/DezusAZ/Wio-Tracker-L1-Pro-with-heltec-v3-baby-radar)**: an RD-03D mmWave radar on a Heltec V3, with a Wio Tracker L1 Pro handheld, ported to **US 915 MHz**.
- **[hbp0_ragnar](https://github.com/DezusAZ/hbp0_ragnar)**: headless Ragnar for the Hackberry Pi Zero and other ARM boards without e-paper.
- **[ESP32-Plane-Radar-AMOLED](https://github.com/DezusAZ/ESP32-Plane-Radar-AMOLED)**: my AMOLED port (CO5300 driver + HUD) of MatixYo's ADS-B plane radar, for the LilyGO T-Display S3 AMOLED.

</details>

---

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,c,py,js,html,bash,arduino,raspberrypi,linux,kali,docker,nginx,git,githubactions,vscode&perline=8&theme=dark" alt="Skills"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white"/>
  <img src="https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white"/>
  <img src="https://img.shields.io/badge/Bluetooth_LE-0082FC?style=flat-square&logo=bluetooth&logoColor=white"/>
  <img src="https://img.shields.io/badge/LoRa%20%2F%20Meshtastic-67EA94?style=flat-square&logo=meshtastic&logoColor=black"/>
  <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white"/>
  <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white"/>
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white"/>
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=flat-square&logo=nmap&logoColor=white"/>
  <img src="https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
</p>

---

## 📈 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=DezusAZ&theme=dark&background=0d1117&ring=00ff9c&fire=00ff9c&currStreakLabel=00ff9c&sideLabels=c9d1d9&dates=8b949e&border=0f3d2e" alt="GitHub streak"/>
</p>


<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ff9c,50:0f3d2e,100:0d1117&height=110&section=footer" width="100%" alt=""/>
</p>
