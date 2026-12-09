# ▶ Kanto Link — Pokémon Red Browser Multiplayer Overworld

A serverless, browser-based multiplayer overworld experience for **Pokémon Red (US)** powered by WebAssembly emulation (**WasmBoy**) and peer-to-peer WebRTC networking (**PeerJS**).

Walk around Kanto with friends in real time, see their live badges and party count, and chat in-browser—with zero backend servers required.

## ✨ Features
- **Bring Your Own ROM (BYOR):** Load your own legally obtained `.gb` / `.gbc` file locally in the browser (cached in `IndexedDB` so you don't have to re-upload every session).
- **Serverless P2P Multiplayer:** Share an invite link to sync player positions, facing directions, in-battle indicators, and custom trainer colors over WebRTC.
- **Live Chat & HUD:** Real-time overworld chat bubbles, chat log, and an online trainer list showing current town/route, Gym Badges, and party count.
- **Persistent Saves & `.redm` Profiles:** Auto-saves battery `SRAM` locally and lets you export/import your trainer profile + save file as a `.redm` backup.

## 🎮 Controls

| Key | Action |
| :--- | :--- |
| **Arrow Keys / WASD** | Move |
| **Z** | A Button |
| **X** | B Button |
| **Space** | Start |
| **Shift** | Select |
| **Tab (Hold)** | Fast-Forward |
| **Enter** | Focus Chat / Send Message |

## 🚀 How to Play
1. Open the live web app: `https://unpaidtaxesdeved.github.io/Kanto-Link/`
2. Click **Load ROM (.gb/.gbc)** and select your local Pokémon Red (US) ROM file.
3. Click **Copy Invite Link** and send the URL to a friend (or paste their Room ID and click **Join Room**).

## ⚖️ Legal Notice
This repository contains **only** original web application code. **No copyrighted ROMs, BIOS files, or Nintendo game assets are included, hosted, or distributed.** Users must supply their own legally dumped game files.

## 👤 Credits
Created by **UnpaidTaxesDevEd** · Licensed under the [MIT License](LICENSE).
