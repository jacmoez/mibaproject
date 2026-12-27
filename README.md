# Motherboard Deep Dive — The Core Innovators

> **COA Mini Project** · Interactive exploration of a computer motherboard built with pure **HTML, CSS & JavaScript**.

---

## Overview

**Motherboard Deep Dive** is a single-page interactive web application that teaches the anatomy of a computer motherboard. It combines:

- A custom **SVG motherboard diagram** with clickable PCB components
- A **category selector** with large icons and small labels
- **All module descriptions rendered on the page** (no clicking required to read)
- Smooth **scroll-to-highlight** when clicking any part on the board or any category card
- Animated **technology background** (rotating HUD rings, drifting circuit traces, glowing particles, scanline sweep)
- **Home / About / Contact Us** navigation sections
- Optional click sound effects (Web Audio API, no external files)

---

##  Quick Start

No build tools or dependencies are required — it runs directly in any modern browser.

### Option 1 — Open directly
1. Download or clone the project folder.
2. Double-click **`Index.html`** (or `index.html`).
3. It opens in your default browser.

### Option 2 — Live Server (recommended)
If you are using **VS Code** with the **Live Server** extension:

1. Right-click `Index.html` → **Open with Live Server**
2. Visit: `http://127.0.0.1:5500/Index.html`

> The URL `http://127.0.0.1:5500/Index.html` is the default Live Server address for this project.

---

##  Features

| Feature | Description |
|---|---|
| **Interactive SVG Motherboard** | Click any PCB part (CPU, RAM, PCIe, Chipset, VRM, M.2, BIOS, I/O, Fan, ATX, Front Panel, SATA) to highlight and scroll to its full description |
|  **Category Selector** | 12 category cards with **large icons + small text** — click to jump to the matching detail card |
| **Always-Visible Descriptions** | All 12 module descriptions (short + long text + 6 spec chips each) are rendered on the page from load |
| **Highlight & Scroll** | Smooth scrolling to the detail card with a glowing border highlight |
|  **Multi-Section Nav** | Sticky navbar with **Home**, **About**, and **Contact Us** sections |
| **Animated Background** | Rotating HUD rings, drifting PCB circuit traces, glowing blue particles, scanline sweep, floating orbs |
| **Click Sound FX** | Subtle Web Audio sine click on interactions (no audio files) |
| **Glow Toggle** | Turn all glows and background animations on/off |
| **Keyboard Navigation** | `←` / `→` to cycle modules, `Enter` / `Space` on focused items |
| **Fully Responsive** | Works on desktop, tablet, and mobile |

---

## Project Structure
