<div align="center">

<!-- Animated Liquid Glass Header Banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:060812,42:60a5fa,76:c084fc,100:fef08a&height=230&section=header&text=Starlight%20Prism%20Studio&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=Universal%20RTX%20Liquid%20Glass%20Audio%20Studio%20%E2%80%A2%20Single-File%2048kHz%20Edition&descAlignY=62&descSize=16&animation=twinkling" alt="Starlight Prism Studio Banner" />

<!-- Animated Typing Tagline -->
<a href="https://github.com/Starlightmii/Starlight_Prism_Studio">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=19&duration=2500&pause=850&color=60A5FA&center=true&vCenter=true&width=780&height=44&lines=8+Real-Time+RTX+WebGL2+Shaders+%2B+10+Atmospheric+Weathers;Dolby+Atmos+%2F+Sony+360+10-Band+EQ+%2B+48kHz+Lossless+WAV;3-Pass+Synced+.LRC+Lyrics+%2B+8+Apple-Style+Motion+Effects;VisionOS+Liquid+Glass+UI+%2B+8+Visualizer+Glass+Droplets;16%2B+Audio-Reactive+3D+Stickers+(PNG+%2F+SVG+%2F+Ctrl%2BV+Import)" alt="Typing Animation" />
</a>

<br/>

<!-- Live Repo & Tech Badges -->
<p>
  <a href="https://github.com/Starlightmii/Starlight_Prism_Studio/releases">
    <img src="https://img.shields.io/github/v/release/Starlightmii/Starlight_Prism_Studio?style=for-the-badge&color=60a5fa&labelColor=0b1022&logo=github" alt="Latest Release" />
  </a>
  <a href="https://github.com/Starlightmii/Starlight_Prism_Studio/stargazers">
    <img src="https://img.shields.io/github/stars/Starlightmii/Starlight_Prism_Studio?style=for-the-badge&color=c084fc&labelColor=0b1022" alt="GitHub Stars" />
  </a>
  <a href="https://github.com/Starlightmii/Starlight_Prism_Studio/network/members">
    <img src="https://img.shields.io/github/forks/Starlightmii/Starlight_Prism_Studio?style=for-the-badge&color=fef08a&labelColor=0b1022" alt="GitHub Forks" />
  </a>
  <img src="https://img.shields.io/badge/Engine-WebGL2%20RTX%20%2B%20Web%20Audio-38bdf8?style=for-the-badge&labelColor=0b1022" alt="WebGL2 RTX" />
  <img src="https://img.shields.io/badge/Audio-48kHz%2016--Bit%20Lossless-c084fc?style=for-the-badge&labelColor=0b1022" alt="48kHz Lossless" />
  <img src="https://img.shields.io/badge/Build-Zero--Dependency%20Single%20HTML-34f5c5?style=for-the-badge&labelColor=0b1022" alt="Single HTML File" />
</p>

<p>
  <a href="#-quick-start"><strong>Quick Start</strong></a> •
  <a href="#-core-studio-architecture"><strong>Features</strong></a> •
  <a href="#-youtube-localhost-companion-server"><strong>YouTube Sync</strong></a> •
  <a href="#%EF%B8%8F-keyboard-shortcuts"><strong>Shortcuts</strong></a> •
  <a href="https://github.com/Starlightmii/Starlight_Prism_Studio/releases"><strong>Download V2</strong></a>
</p>

</div>

---

> [!IMPORTANT]
> **100% Standalone Single-File Studio (`starlight_prism_studio-v2.html`):** No `npm install`, no build pipeline, and no external assets required. Ships with an embedded **48 kHz 16-bit Stereo Lossless WAV** studio overture (`Starlight Prism Overture`), 8 GLSL RTX shaders, 10 particle weather systems, a 10-band Dolby/Sony DSP rack, and a 3-pass synced lyrics engine packed into a single portable HTML file.

---

## ✨ Core Studio Architecture

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🪟 VisionOS Liquid Glass UI</h3>
      <ul>
        <li>Refractive <b>Liquid Glass</b> Starlight header, dynamic song-copyright footer, and creator modal with rotating prismatic rims & pointer-tracking specular highlights.</li>
        <li><b>5 Glass Blur Presets:</b> <code>0ms Optical</code>, <code>10px Crisp</code>, <code>24px Liquid</code>, <code>36px Frosted</code>, <code>52px Hyper</code>.</li>
        <li><b>5 Surface Textures:</b> <code>Liquid</code>, <code>Brushed</code>, <code>Carbon</code>, <code>Grain</code>, and <code>1-Bit Dither</code>.</li>
        <li><b>14 Studio &amp; Game Themes</b> (Starlight, Genshin: Teyvat/Inazuma/Fontaine/Sumeru/Natlan, Frieren Moon, Zero Two Rose, Cyberpunk 2077, Valorant Radiant, Amber CRT, Emerald Aurora, Soft Crystal, Midnight Prism) + live <b>4-Channel RGB Picker</b>.</li>
        <li>Auto-saves all preferences to <code>localStorage</code> with floating Liquid Glass toast alerts.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🌌 8 RTX WebGL2 Shaders &amp; 10 Weathers</h3>
      <ul>
        <li><b>8 GLSL Shaders:</b> <i>Liquid Silk Fluid</i>, <i>Gerstner Wave Ocean</i>, <i>Aurora Borealis</i>, <i>Nebula Spiral Vortex</i>, <i>Teyvat Celestial Rift</i>, <i>Synthwave 3D Grid</i>, <i>Cyber Tunnel Warp</i>, and <i>Liquid Chrome Caustics</i> (+ automatic 2D Canvas fluid fallback).</li>
        <li><b>Shader Overlays:</b> 5-Ribbon audio waves, twinkling starlight field, pointer velocity ripples, and beat-reactive RGB split.</li>
        <li><b>10 Atmospheric Weather FX:</b> Glass Drops, Neon Rain, Thunderstorm (with audio-triggered lightning), Blizzard Snow, Sandstorm, Sakura Petals, Fireflies, Starfall Meteors, Matrix Rain, and Clear.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>💿 Interactive Turntable, Visualizers &amp; Meters</h3>
      <ul>
        <li><b>7 Vinyl Disc Finishes:</b> Obsidian Grooves, Holo Prism, 24K Gold Foil, Frosted Liquid Glass, Picture Disc, Sakura Marble, and Plasma Neon.</li>
        <li>Click vinyl to Play/Pause, selectable RPM (<code>33⅓</code> / <code>45</code> / <code>78</code>), bass disc pulse, and realistic tonearm groove sweep (<code>24° → 39°</code>).</li>
        <li><b>4 Song Tile Layouts:</b> Turntable + Sleeve, Hologram Disc, Banner Hero, and Compact Rack.</li>
        <li><b>6 Retro Meters:</b> Analog VU Needles, 16-LED Peak Hold Matrix, Neon Plasma Bar, Nixie VFD Tubes (<code>dB</code>), Circular Arc Rings, and Hidden.</li>
        <li><b>8 Animated Liquid Glass Droplets</b> morphing with bass/mid and drawing live circular harmonic rings + <b>6 Interactive Visualizers</b>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎤 3-Pass Synced Lyrics &amp; Dolby / Sony DSP</h3>
      <ul>
        <li><b>Dedicated Lyrics Finder Submenu:</b> Queries <b>LRCLIB Exact</b> (<code>/api/get</code>) → <b>LRCLIB Structured</b> → <b>Broad Search</b> → <b>Lyrist</b> → <b>Lyrics.ovh</b> → <b>Local Cache</b> with strict English / Hindi / Japanese script scoring.</li>
        <li><b>8 Apple-Style Lyrics Effects:</b> Braccato Fill, Expressive Spring, Karaoke Wipe, 3D Flip, Wave Float, Pulse Pop, Neon Glow, Classic + 5 progressive edge blur modes.</li>
        <li><b>Live Sync Tools:</b> <code>⊙ Snap</code> active line to beat, <code>±0.1s</code> offset stepper, font scaler, and full <code>.LRC</code> editor/import/export.</li>
        <li><b>10-Band ISO EQ (32Hz–16kHz):</b> 9 presets (Dolby Atmos Music/Cinema, Sony 360/Extra Bass, Apple Spatial, Bose Warmth, Vocal, Vinyl, Flat) + Warm Damped Echo, Hall Reverb, Stereo Panner, Slowed+Reverb, Nightcore &amp; Limiter.</li>
      </ul>
    </td>
  </tr>
</table>

---

## ⭐ Interactive 3D Stickers & Responsive Automator

> [!TIP]
> **Spawn Custom 3D Stickers Instantly:** Drag-and-drop any PNG/SVG/GIF directly onto the studio window, paste raw `<svg>...</svg>` code, upload files in the **★ 3D Stickers** tab, or simply press **`Ctrl + V`** to paste any image straight from your clipboard!

| Module | Capabilities |
| :--- | :--- |
| **★ 3D Stickers Studio** | 16 built-in vector stickers + PNG / SVG / WebP / GIF / URL / `<svg>` / Clipboard Paste; draggable anywhere with 4 audio-reactive physics modes (`Bass Bounce`, `Treble Spin`, `Mid Orbit`, `Heartbeat Pulse`). |
| **✧ Cinematic Ambient Mode** | Press **`V`** for full-screen RTX shaders, live audio visualizer, floating cover art, and 3-line synced lyrics HUD. |
| **⚙ Viewport & GPU Automator** | Automatically detects **Desktop**, **Tablet**, and **Phone** viewports to optimize WebGL render scale, particle density, blur intensity, and grid layout in real time (or override manually). |
| **▶ Universal Audio Sources** | Embedded 48kHz Lossless WAV, Drag-and-Drop Local Audio (MP3/FLAC/WAV/OGG), Direct Stream URLs, Multi-Track Queue, A-B Section Looping, and Full-Length YouTube Client. |

---

## 🚀 Quick Start

### Option 1 — Instant Offline Launch (Local Audio & Built-in 48kHz WAV)

```bash
git clone [https://github.com/Starlightmii/Starlight_Prism_Studio.git](https://github.com/Starlightmii/Starlight_Prism_Studio.git)
cd Starlight_Prism_Studio
```

Open `starlight_prism_studio-v2.html` directly in **Chrome, Edge, Brave, or Firefox** and press **`Space`** to play the embedded 48kHz lossless track—or drag any local song onto the window.

### Option 2 — Full YouTube Sync Mode (`localhost:8080`)

> [!NOTE]
> Browsers restrict YouTube IFrame JS API referrer origins on `file://` (causing YouTube Error 153). Use the built-in zero-dependency companion server for 100% synced YouTube playback and unlimited direct YouTube search.

1. Open `starlight_prism_studio-v2.html` and click **`© Starlight`** (or the **`▶ YouTube & Queue`** tab).
2. Click **`⬇ Download starlight_server.py`** and save it next to the HTML file.
3. Launch the local server:

```bash
python3 starlight_server.py
```

The studio automatically opens at `http://localhost:8080/starlight_prism_studio-v2.html` with full YouTube API playback, live metadata/cover art sync, and local `/api/yt-search` support.

---

## ⌨️ Keyboard Shortcuts

<details open>
<summary><strong>Click to expand / collapse Studio Hotkeys</strong></summary>

<br/>

| Shortcut | Action |
| :---: | :--- |
| `Space` | Play / Pause (or click the spinning Vinyl Platter) |
| `←` / `→` | Seek backward / forward 5 seconds |
| `V` | Toggle **Cinematic Ambient Mode** (Visualizer + Synced Lyrics HUD) |
| `F` | Toggle Fullscreen |
| `L` | Toggle Track Loop |
| `M` | Mute / Unmute |
| `Ctrl + V` | Paste any clipboard image directly as a draggable 3D Sticker |

</details>

---

## 👤 Credits & Rights

> [!CAUTION]
> **Universal Media Rights:** All musical, visual, and lyrical copyrights belong strictly to the respective artists, record labels, and publishers of any media you load or stream. The bottom Liquid Glass banner dynamically attributes the active track during playback.

* **Creator & Visionary:** **[Starlight (Pankaj)](https://github.com/Starlightmii)**
* **Repository:** [Starlightmii/Starlight_Prism_Studio](https://github.com/Starlightmii/Starlight_Prism_Studio)
* **Architecture:** Gemini × Starlight Prism V2 — Universal RTX Liquid Glass Audio Studio

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:fef08a,35:c084fc,70:60a5fa,100:060812&height=115&section=footer&animation=fadeIn" alt="Starlight Footer Wave" />
