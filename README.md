# Arcane Gambit

![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D_WebGL-000000?style=flat-square&logo=three.js&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Multiplayer-010101?style=flat-square&logo=socket.io&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-Tested-6E9F18?style=flat-square&logo=vitest&logoColor=white)

A **3D Tactical Card-Chess Game** built for 2-player PvP and AI duels. Designed so players of different chess skill levels can compete and enjoy dramatic comebacks through deckbuilding and tactical card synergies—while keeping competitive PvP balance intact.

> **Live Demo:** [https://arcane-gambit-ckne.onrender.com/](https://arcane-gambit-ckne.onrender.com/)  
> *(Note: Hosted on Render's free tier—initial load may take 30–50 seconds while the server wakes up.)*

---

## Showcase Media

<!-- Replace with your gameplay screenshots or GIFs -->
*Screenshots and gameplay video coming soon. Try the live demo above!*

---

## Core Gameplay

Each turn follows a tactical loop:
1. **Draw** cards from a 71-card deck (75 in Chaos Party mode).
2. **Gain Energy** to play up to 2 cards per turn.
3. **Play Cards** across 9 distinct categories: *Upgrades, Spells, Traps, Fields, Curses, Missions, Arenas, Chaos,* and *Relics*.
4. **Move a Piece** on a custom 3D chessboard where card effects dynamically alter movement rules and board state.

---

## Technical Highlights & Architecture

- **Custom Chess & Card Engine (`TypeScript`):** Built a custom move generator and rule engine from scratch (without `chess.js`) to support dynamic card-modified movement, traps, and board invariants.
- **Pure Reducer Architecture:** Deterministic `apply(state, action) -> { state, events }` engine completely decoupled from DOM/Three.js, with seeded RNG stored in state for deterministic replays and bot simulations.
- **Server-Authoritative Multiplayer (`Node.js` + `Socket.IO`):** Real-time room-based online duels with server-side state masking (`maskState` & `redactEvents`) so hidden hands, traps, and secrets are never leaked to the opponent's client.
- **3D Rendering & Animation (`Three.js` + `GSAP`):** Custom 3D board, animated piece/card transitions, and responsive HTML/CSS HUD overlay supporting desktop, half-screen, and mobile viewports.
- **AI Bot & Data-Driven Balancing:** Multi-difficulty AI bots (Beginner to Hard) running in a Web Worker, paired with an automated bot-vs-bot simulation CLI (`npm run balance`) to measure win rates and tune card balance across multiple rule iterations.
- **Automated Testing (`Vitest`):** Unit and invariant tests covering card effects, edge-case restrictions, and check/checkmate interactions.
- **Cross-Platform Exploration (`Roblox / Luau`):** Completed a technical spike transpiling the pure TypeScript engine and AI bot to Lua 5.1/Luau via TypeScriptToLua with identical move-by-move determinism.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Language** | TypeScript (strict mode) |
| **3D & Animation** | Three.js, GSAP |
| **Build & Tooling** | Vite, Vitest |
| **Multiplayer Backend** | Node.js, Socket.IO |
| **Deployment** | Render |

---

## Source Code Availability

This repository is a **public showcase** for portfolio purposes. The full source code is kept in a **private repository**, and I am happy to walk through the architecture, engine design, and codebase during an interview.
