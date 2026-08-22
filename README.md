# ☁️ CloudPlayer

**CloudPlayer** is a lightweight, modern, and mobile-friendly web video player built with HTML5, CSS3, and Video.js. It allows users to stream videos directly using any direct download link or streaming manifest URL seamlessly in their web browser.

---

## ✨ Features

- **Universal Format Support:** Play almost any standard video format directly from a link:
  - MP4, MKV, AVI, MOV, WEBM
  - HLS / M3U8 (HTTP Live Streaming)
  - DASH (.mpd)
  - FLV (Flash Video)
- **Interactive UI Controls:** Built-in `-10s` (Rewind) and `+10s` (Fast Forward) buttons conveniently placed right next to the volume panel in the player control bar.
- **Keyboard Shortcuts (PC):**
  - <kbd>Space</kbd> : Play / Pause
  - <kbd>→</kbd> : Fast Forward 10 seconds
  - <kbd>←</kbd> : Rewind 10 seconds
  - <kbd>F</kbd> : Toggle Fullscreen / Minimize
- **Fully Responsive & Mobile-Friendly:** Optimized for smartphones, tablets, and desktop computers with touch-friendly controls.
- **No Backend Required:** Static web application hosted for free via GitHub Pages.

---

## 🚀 How to Use

1. Open your hosted CloudPlayer website.
2. Paste any direct video download link or streaming link into the input box.
3. Click the **"Play"** button and enjoy your media!

> **Note:** Ensure that the direct links you use allow **CORS (Cross-Origin Resource Sharing)** so the browser can stream the content properly without blocks.

---

## 🛠️ Built With

- [Video.js](https://videojs.com/) - HTML5 Video Player framework
- [VideoJS HTTP Streaming (VHS)](https://github.com/videojs/http-streaming) - For HLS/M3U8 support
- [Flv.js](https://github.com/bilibili/flv.js) - For FLV format support

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
