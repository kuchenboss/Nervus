<div align="center">

```
 ███╗   ██╗███████╗██████╗ ██╗   ██╗██╗   ██╗███████╗
 ████╗  ██║██╔════╝██╔══██╗██║   ██║██║   ██║██╔════╝
 ██╔██╗ ██║█████╗  ██████╔╝██║   ██║██║   ██║███████╗
 ██║╚██╗██║██╔══╝  ██╔══██╗╚██╗ ██╔╝██║   ██║╚════██║
 ██║ ╚████║███████╗██║  ██║ ╚████╔╝ ╚██████╔╝███████║
 ╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝  ╚═══╝   ╚═════╝ ╚══════╝
```

### The nervous system for your hardware.

**Herstellerunabhängige Hardware-Control-Suite für Linux**
*Peripherie · RGB · Lüfter · AIO — ein Nervensystem, keine zehn Tools*

[![Status](https://img.shields.io/badge/status-in%20development-9D6BFF?style=for-the-badge)](#status)
[![Platform](https://img.shields.io/badge/platform-linux-4D9FFF?style=for-the-badge&logo=linux&logoColor=white)](#)
[![Backend](https://img.shields.io/badge/backend-go-4D9FFF?style=for-the-badge&logo=go&logoColor=white)](#tech-stack)
[![Frontend](https://img.shields.io/badge/frontend-flutter-9D6BFF?style=for-the-badge&logo=flutter&logoColor=white)](#tech-stack)
[![License](https://img.shields.io/badge/license-TBD-gray?style=for-the-badge)](#lizenz)

</div>

---

iCUE gibt's nicht für Linux. Die Community-Alternativen (OpenRGB, ckb-next, OpenLinkHub) decken jeweils nur ein Stück des Puzzles ab — RGB *oder* Lüfter *oder* Battery, mit unterschiedlicher UI, unterschiedlichem Daemon, unterschiedlichem Gefühl.

**Nervus bündelt alles in einem System:** eine Architektur, ein Daemon, eine UI — und komplett herstellerunabhängig, damit es nicht in fünf Jahren wieder an einer neuen Marke scheitert.

> Gebaut auf den offenen Protokoll-Erkenntnissen von ckb-next, OpenLinkHub und liquidctl — nicht neu erfunden, sondern neu zusammengesetzt.

## ⚡ Warum Nervus?

| | Bestehende Tools | Nervus |
|---|---|---|
| **Coverage** | RGB *oder* Fans *oder* Battery | Alles in einem Ökosystem |
| **Marken** | Meist Corsair-only oder Fan-only | Herstellerneutrale Registry — jedes Gerät ein Eintrag |
| **UI** | GTK-Fremdkörper, Web-Dashboard | Natives Flutter, Dark/Glassmorphism |
| **Erweiterbarkeit** | Hardcoded pro Gerät | Plugin-artige Device-Registry |
| **Zugriff** | Nur UI oder nur CLI | Beides, aus einem Daemon |

## 🧩 Module

### 🖱️ Peripherie-Modul *(Corsair)*
Battery-Monitoring · RGB-Control · DPI-Profile · Makros — für Tastatur, Maus und Headset.

### 🌀 Fan/AIO-Controller *(herstellerneutral)*
Lüfter- und Pumpensteuerung für beliebige Hub-Hardware (Corsair Commander, NZXT, Lian Li, Aquacomputer, etc.) über eine einheitliche API. Kein Vendor-Lock-in — jeder Hub ist nur ein Registry-Eintrag.

## 🧠 Architektur-Prinzip

```
┌─────────────────────────────────────────────┐
│               Nervus Daemon (Go)             │
│                                               │
│   Device-Registry  →  HID-Transport-Layer    │
│   (VID/PID + Reports)   (Feature/Input)      │
│                                               │
│   Auto-Discovery + Hot-Plug (udev)           │
└───────────────┬───────────────┬─────────────┘
                │               │
         Peripherie-Modul  Fan/AIO-Modul
                │               │
        ┌───────┴───────────────┴───────┐
        │      Flutter UI  /  CLI       │
        └────────────────────────────────┘
```

Beide Module teilen sich dasselbe Fundament:

- **Device-Abstraction-Layer** — generisches Interface mit Capability-Flags (`HasBattery`, `HasRGB`, `HasDPI`, `HasFanControl`, `HasPumpControl`, `HasTempSensor`)
- **Device-/Hub-Registry** — JSON/YAML-Datenbank mit VID/PID + Report-Formaten, kein Hardcoding pro Gerät
- **HID-Transport-Layer** — generischer Reader/Writer für Feature- und Input-Reports
- **Multi-Channel-Datenmodell** — ein Hub kann mehrere Kanäle (Lüfter, Pumpe, Sensoren) haben
- **Auto-Discovery + Hot-Plug** — Geräte werden zur Laufzeit erkannt, kein Neustart nötig

> Neue Hardware unterstützen heißt: **neuer Registry-Eintrag, kein Code-Umbau.**

## 📍 Status

🚧 **In aktiver Entwicklung** — Phase 1 (Fundament & Kernfunktionen)

## 🗺️ Roadmap

<details open>
<summary><b>Phase 1 — Fundament & Kernfunktionen</b> (MVP)</summary>
<br>

- [ ] Device-Abstraction-Layer
- [ ] Device-/Hub-Registry
- [ ] HID-Transport-Layer
- [ ] Multi-Channel-Datenmodell
- [ ] Auto-Discovery + Hot-Plug
- [ ] Battery-Monitoring (generisch)
- [ ] Notification-System (dbus/notify-send)
- [ ] Minimal-UI: Geräteliste + Status
- [ ] Config/Persistence
- [ ] Sensor-Reading generisch (RPM, Temp)
- [ ] PWM-Control generisch
- [ ] Anti-Stall-Schutz
- [ ] Startup-Boost
- [ ] Alert-System
- [ ] CLI-Interface

</details>

<details>
<summary><b>Phase 2 — Erweiterung & Komfort</b></summary>
<br>

- [ ] RGB-Control-Modul (inkl. Multi-Device-Sync)
- [ ] DPI-Profile
- [ ] Makro-Engine
- [ ] Per-App-Profile-Switching
- [ ] Battery-Historie
- [ ] Custom Fan-Curves UI
- [ ] Multi-Sensor-Input für Kurven
- [ ] Externe Temp-Quellen (lm-sensors)
- [ ] Noise-Normalized-Curves
- [ ] History/Logging als Zeitreihe
- [ ] Übergreifendes Profile-System
- [ ] Gemeinsames Hardware-Hub-Dashboard
- [ ] System-Tray-Integration
- [ ] Config-Export/Import
- [ ] Diagnostics/Logging für unbekannte Geräte

</details>

## 🛠️ Tech-Stack

<div align="center">

| Layer | Technologie |
|---|---|
| **Backend** | Go — HID-Kommunikation, Discovery, Business-Logik |
| **Frontend** | Flutter — Desktop, Glassmorphism-UI |
| **Persistence** | SQLite |
| **Referenzprojekte** | [ckb-next](https://github.com/ckb-next/ckb-next) · [OpenLinkHub](https://github.com/jurkovic-nikola/OpenLinkHub) · [liquidctl](https://github.com/liquidctl/liquidctl) |

</div>

## 🎨 Design-Sprache

<div align="center">

`#0D0E14` Background · `#4D9FFF` Electric Blue · `#9D6BFF` Violet

**Dark. Glassmorphism. Ambient glow.**
Konsistent mit dem restlichen Fillystudio-Ökosystem (Philox/MyPhiloEngine).

</div>

## 📜 Lizenz

Noch nicht final entschieden — aktuell **All Rights Reserved** während der Entwicklungsphase, **AGPL-3.0** als Kandidat für spätere Veröffentlichung.

---

<div align="center">

Teil des **[Fillystudio](https://github.com/Fillystudio)** Projekt-Ökosystems.

*Ein Nervensystem für deine Hardware.*

</div>
