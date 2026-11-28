# Nightscout CGM Pro for AWTRIX NG (Ulanzi TC002)

![Nightscout CGM Pro Preview](preview.jpg)

A clean, high-visibility 4-panel Nightscout CGM dashboard designed specifically for the **52×16 LED matrix** on the **Ulanzi TC002 (AWTRIX NG)**.

## ✨ Features
- **4 Customizable Panels (Enable/Disable individually):**
  1. **Main View:** Large gradient glucose digits, animated blood drop, delta, and a color-coded mini trend graph.
  2. **Detail View:** Animated trend arrow, delta, reading age (minutes ago), and recent min–max range.
  3. **Full-Screen Graph:** Vibrant 52px glucose history curve with a scanning glow and scrolling current reading.
  4. **Statistics:** Animated EKG icon with estimated A1c (eA1c) and Mean Blood Glucose (MBG).
- **Global Unit Support:** One-click switch between **mmol/L** and **mg/dL**.
- **Cloud & Local Ready:** Supports both `https://` cloud Nightscout (with optional Access Token) and local `http://` servers.
- **Memory-Safe:** Fetches the last 16 entries (`count=16`) to keep the ESP32 running smoothly without crashes.

![Panels Overview](panels.jpg)

## ⚙️ Installation
1. Install directly from **AWTRIX Hub** inside your AWTRIX NG web UI, or download `NightscoutCGM.ax` from this repository and upload it manually.
2. Open the app settings in AWTRIX NG, enter your **Nightscout URL** (and optional **Access Token**), choose your units (`mmol/L` or `mg/dL`), and pick which panels you want to show.

## ⚠️ Medical Disclaimer
This application is a community-made display tool for informational purposes only. **It is NOT a certified medical device.** Do not use it to make insulin dosing or treatment decisions. Always verify readings with your primary CGM receiver or a blood glucose meter.

## 📄 License
MIT License — free to use, modify, and share.
