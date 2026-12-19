# ❄️ WALL-V Winter Characters & Frosted Snow (`wallv_winter_characters`)

![MyBB](https://img.shields.io/badge/MyBB-1.8.x-00adef?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0-161b22?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-success?style=flat-square)

A lightweight, zero-template-edit **MyBB 1.8** plugin that adds a silky frosted snowdrift & glossy ice ledge along your header/breadcrumb bar, paired with playful pixel-art winter characters (sledders, walkers, snowball throwers, and mini snowman builders) that appear on visit or when users go AFK.

Built for **WALL-V** and designed to work seamlessly on **all MyBB 1.8 themes** (dark mode, light mode, and custom layouts).

---

## 📸 Screenshots

| | |
|---|---|
| ![Header Snowbank & Characters](https://i.ibb.co/bk9xt5Q/image.png) | ![Winter Characters in Action](https://i.ibb.co/27nn02MQ/image.png) |
| ![WALL-V Winter Theme Preview](https://i.ibb.co/gMtyF665/image.png) | |

---

## ✨ Features

- **Universal Theme Support:** Injects cleanly via MyBB's `pre_output_page` hook—**zero template edits required**.
- **Permanent Buttery-Smooth Ice Ledge:** Layered pillowy snowdrifts, glossy rounded ice drips, and subtle frost glints that automatically snap onto your breadcrumb/navigation bar and remain visible while browsing.
- **Playful Pixel-Art Characters (Zero External Images):** Crisp HTML5 `<canvas>` pixel sprites with flapping scarves, curved sled trails, snowball splashes, and mini snowmen that build and gently melt.
- **Smart Anti-Boredom Lifecycle:**
  - Plays briefly when a visitor loads a page (configurable).
  - Smoothly fades out as soon as the user clicks, scrolls, or types (with a 1.5s grace period).
  - Auto-hides after a configurable max duration.
  - Reappears automatically when the user goes AFK (e.g. reading a long thread).
- **0% CPU Usage When Hidden:** Cancels `requestAnimationFrame` completely once faded out.
- **Non-Blocking UI:** Uses `pointer-events: none` so every link, button, and search input stays 100% clickable.

---

## 📦 Installation

1. Download or clone this repository.
2. Upload `inc/plugins/wallv_winter_characters.php` to your forum's `inc/plugins/` directory.
3. Go to **Admin CP → Configuration → Plugins**.
4. Find **Winter Characters & Frosted Snow** and click **Install & Activate**.
5. Customize your timers and appearance in **Admin CP → Configuration → Settings → Winter Characters & Snow**.

---

## ⚙️ Admin CP Settings

| Setting | Default | Description |
|---|---|---|
| **Enable Winter Plugin** | `Yes` | Global on/off switch. |
| **Permanent Ice & Snowdrift Ledge** | `Yes` | Keeps the snowbank & glossy ice drips visible even after characters hide. |
| **Ice Ledge Position** | `auto` | Auto-snaps to your breadcrumb bar, or set a manual pixel value (e.g. `160`). |
| **Characters & Snow Zone** | `Header` | Choose between **Header / Snowbank Playground** or **Full Screen Overlay**. |
| **Header Zone Height (px)** | `290` | Height of the animated playground in Header mode. |
| **Show Characters on Page Load** | `Yes` | Plays falling snow and characters immediately when a page loads. |
| **Hide Characters When User Clicks/Scrolls** | `Yes` | Fades out the moving snow/characters on user interaction (ice ledge stays). |
| **AFK Reappear Delay (Seconds)** | `18` | Inactivity time before characters & falling snow return (`0` to disable). |
| **Max Character Duration (Seconds)** | `90` | Auto-hides moving characters after X seconds. |
| **Number of Mini Characters** | `6` | Number of active pixel characters (`1`–`20`). |
| **Snowflake Density** | `55` | Number of falling snowflakes (`10`–`150`). |

---

## 🛠️ Compatibility

- **MyBB Version:** `1.8.x`
- **PHP:** `7.4+` / `8.x`
- **Browsers:** All modern desktop & mobile browsers (Chrome, Firefox, Safari, Edge)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and share it on your MyBB forums.
https://ecorplab.xyz 
https://ko-fi.com/wall_v
-vee
