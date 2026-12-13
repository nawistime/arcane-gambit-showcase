<div align="center">

# Arcane Gambit

**A 3D Tactical Card-Chess Game built for 2-player PvP and AI duels.**

*Designed so players of different chess skill levels can compete and enjoy dramatic comebacks through deckbuilding, Relics, and tactical card synergies—while preserving competitive PvP balance.*

[![Play Live Demo](https://img.shields.io/badge/Live_Demo-Play_Arcane_Gambit-D4AF37?style=for-the-badge)](https://arcane-gambit-ckne.onrender.com/)

![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D_WebGL-000000?style=flat-square&logo=three.js&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Multiplayer-010101?style=flat-square&logo=socket.io&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-Tested-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Render](https://img.shields.io/badge/Render-Deployed-46E3B7?style=flat-square&logo=render&logoColor=black)

<sub><em>Note: Hosted on Render's free tier — initial load may take 30–50 seconds while the server wakes up.</em></sub>

<br />

<img src="./assets/gameplay.png" alt="Arcane Gambit 3D Gameplay" width="100%" />

</div>

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/menu.png" alt="Arcane Gambit Main Menu" width="100%" />
      <br />
      <sub><strong>Main Menu</strong> · Online rooms, local duel, vs AI, interactive tutorial, and achievements</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/card-book.png" alt="Arcane Gambit Card Book" width="100%" />
      <br />
      <sub><strong>Card Book & Collection</strong> · 53 unique cards and Relics across 9 tactical categories</sub>
    </td>
  </tr>
</table>

---

## Core Gameplay Loop

Each turn combines chess positioning with card-game resource management:

1. **Draw** from a shared 71-card deck (75 cards in Chaos Party mode).
2. **Gain Energy** and play up to **2 cards per turn**.
3. **Combine 9 Card Categories:** *Upgrades, Spells, Traps, Fields, Curses, Missions, Arenas, Chaos,* and *Relics*.
4. **Move a Piece** on a custom 3D chessboard where active upgrades, traps, and field effects dynamically alter legal moves and board rules.

---

## Technical Highlights & Architecture

- **Custom Chess & Card Engine (`TypeScript`):** Built a custom move generator and rule engine from scratch (without `chess.js`) to support card-modified movement rules, piece upgrades, traps, and board invariants.
- **Pure Reducer Architecture:** Deterministic `apply(state, action) -> { state, events }` engine completely decoupled from DOM and Three.js, with seeded RNG stored in state for deterministic replays and bot simulations.
- **Server-Authoritative Multiplayer (`Node.js` + `Socket.IO`):** Real-time room-based online duels with server-side state masking (`maskState` & `redactEvents`) so hidden hands, traps, and secrets are never leaked to the opponent's client.
- **3D Rendering & Responsive HUD (`Three.js` + `GSAP`):** Custom 3D chessboard, animated piece/card transitions, and responsive HTML/CSS overlay verified across desktop, half-screen, and mobile viewports.
- **AI Bot & Data-Driven Balancing:** Multi-difficulty AI bots (Beginner to Hard) running in a Web Worker, paired with an automated bot-vs-bot simulation CLI (`npm run balance`) to measure win rates and tune card balance across rule iterations.
- **Automated Testing (`Vitest`):** Unit and invariant tests covering card effects, edge-case restrictions, and check/checkmate interactions.
- **Cross-Platform Exploration (`Roblox / Luau`):** Completed a technical spike transpiling the pure TypeScript engine and AI bot to Lua 5.1/Luau via TypeScriptToLua with identical move-by-move determinism.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Language** | TypeScript (strict mode) |
| **3D & Animation** | Three.js, GSAP |
| **Build & Testing** | Vite, Vitest |
| **Multiplayer Backend** | Node.js, Socket.IO |
| **Deployment** | Render |

---

## Source Code Availability

This repository is a **public showcase** for portfolio purposes. The full source code is maintained in a **private repository**, and I am happy to walk through the engine architecture, multiplayer state masking, and balancing pipeline during an interview.
