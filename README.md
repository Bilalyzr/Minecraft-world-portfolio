<!-- ============================================================
     PROJECT HEADER
     ============================================================ -->

<div align="center">

# Chronicles of Bilal — 3D Storytelling Portfolio World

**An interactive, physically-lit 3D Minecraft Spring Storytelling World built for Mohammed Bilal A—powered by React 19, Three.js / React Three Fiber v9, Rapier 3D WASM Physics, Custom GLSL Shaders, and Tailwind CSS v4.**

[![React](https://img.shields.io/badge/React-19.1-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-0.175-000000?style=flat&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Bilalyzr/Minecraft-/pulls)

[**Resume PDF**](public/Mohammed_Bilal_A_Resume.pdf) · [**Report Bug**](https://github.com/Bilalyzr/Minecraft-/issues/new?labels=bug) · [**Request Feature**](https://github.com/Bilalyzr/Minecraft-/issues/new?labels=enhancement)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Testing & Verification](#-testing--verification)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🔍 Overview

### The Problem
Traditional developer portfolios are static lists of links and bullet points that fail to convey technical depth, engineering craft, or personality in a memorable way. Recruiters and collaborators often spend less than a minute scanning a page without getting a tangible sense of what the engineer can actually build.

### The Solution
**Chronicles of Bilal** transforms a software engineer's resume into a playable, physically simulated 3D voxel-style spring valley. Visitors customize their own 3D explorer avatar, drive vehicles across bridges and trails, converse with NPC guides, and explore interactive 3D project pavilions—all backed by real-time lighting, procedural PBR textures, and persistent local project storage.

### Highlights
- 🏛 **6 Interactive Story Chapters** mapping real-world engineering projects, internship experience, academics, and hackathon wins
- 🎨 **6 Character Archetypes** with customizable **7 Headgear/Hairstyles**, **4 Outfit Cuts**, **3 Back Gear options**, and custom color palettes
- 🚗 **3 Driveable Spring Vehicles** with articulated seated kinematics
- 🖥 **Animated 640×360 3D Pavilion Screens** + live `+ Add Project` spawner persisted in `localStorage`

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎭 **Visitor Onboarding & Character Gate** | Visitors enter their name, select a role badge, pick from 6 Character Archetypes (*Sakura Storyteller*, *AI Cyber Sentinel*, *Industrial Architect*, *Executive Talent Scout*, *Blossom Botanist*, *Hackathon Champion*), and customize headgear, outfit cuts, back gear, and colors before spawning. |
| 🪞 **Sakura Style & Outfit Atelier** | Dedicated 3D space on the West Blossom Courtyard (`[-19.5, 0, 1.5]`) with a holographic mirror arch, 3 rotating mannequin podiums (center podium mirrors the visitor's live outfit), and proximity interaction (`[C]` or `[Enter]`). |
| 📖 **6 Resume-Driven Story Chapters** | Interactive pavilions covering *THOZHIRPORUL* (Industrial GIS/AI), *Dual-Layer AI Firewall* (FastAPI + XGBoost), *Credit Card Fraud Detection ML Engine*, *Sasha Infinity Internship*, *Academic Citadel (MCA 8.3 / BCA 7.9)*, and *Hall of Champions* (SIF Pitch Fest 2026 Winner, SDG Hackathon 2026 Finalist, SIH 2025 Qualifier, Niral Thiruvizha 3.0 Top 500). |
| 🏗 **Dynamic Project Builder & Spawner** | Click **`+ Add Project`** in the HUD or Directory to add, edit, or delete portfolio projects. Persisted in `localStorage` and rendered as live 3D Pavilions with animated 640×360 screens, NPC specialist guides, and minimap teleport pins. |
| 🚙 **3 Driveable Spring Vehicles** | Summon and drive `[1]` **Sakura Trail 4x4 Safari**, `[2]` **Blossom GT Roadster**, or `[3]` **Meadow Breeze Scooter** with your customized avatar seated behind the wheel. |
| 🌗 **Evening / Night Atmosphere & Quality Tiers** | Switch between `evening` and `night` lighting, toggle procedural Web Audio sound effects, and choose `ultra`, `balanced`, or `performance` DPR/antialiasing tiers. |

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **UI & Framework** | React 19, TypeScript 5.7, Tailwind CSS v4, Lucide React |
| **3D Engine & Shaders** | Three.js (`0.175`), React Three Fiber v9, `@react-three/drei`, `@react-three/postprocessing`, Custom GLSL Shaders |
| **Physics** | `@react-three/rapier` v2 (Rapier 3D WASM) |
| **State & Persistence** | Zustand v5, Browser `localStorage` |
| **Audio** | Procedural Web Audio API (`soundEngine.ts`) |
| **Build Tooling** | Vite 6.2, `tsc -b` |

---

## 🏗 Architecture

```mermaid
flowchart TB
    UI["UI Overlay (HUD, Onboarding Gate, Modals, Minimap, Mobile Controls)"] --> Store["Zustand Store (useWorldStore.ts)"]
    Store <--> LS[("localStorage Persistence")]
    Store --> Exp["3D Experience (Experience.tsx)"]

    subgraph Scene["React Three Fiber + Rapier 3D Physics"]
        Exp --> World["World Environment (Terrain, SpringWater, SpringFoliage, SkyAtmosphere, SakuraParticles)"]
        Exp --> Player["PlayerController + VoxelCharacterModel"]
        Exp --> Vehicles["VehicleSystem (3 Driveable Vehicles)"]
        Exp --> Pavilions["ProjectPavilions (640x360 Canvas Screens)"]
        Exp --> Wardrobe["WardrobeBoutique (Outfit Atelier)"]
        Exp --> NPCs["NPCSystem (Chapter & Project Guides)"]
        Exp --> Rig["CameraRig + PostProcessing"]
    end

    Exp --> Audio["Procedural Sound Engine (soundEngine.ts)"]
```

**Key design decisions:**
- **Zustand (`useWorldStore.ts`) for UI ↔ 3D synchronization**: Keeps React Three Fiber frame loops decoupled from React UI re-renders while coordinating teleports, vehicle summoning, modal state, quality tiers, and `localStorage` persistence.
- **Rapier 3D WASM (`@react-three/rapier`)**: Provides deterministic rigid-body collisions for terrain, bridges, player movement, and vehicle driving physics.
- **Procedural PBR & Canvas Textures (`pbrTextures.ts`, `projectScreenRenderer.ts`)**: Generates crisp textures and live 640×360 project display screens in-browser without external asset-server dependencies.

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) `>= 18.x` (recommended `>= 20.x`)
- `npm` (included with Node.js)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Bilalyzr/Minecraft-.git
cd Minecraft-

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

The app will be available at `http://localhost:5173/` (or `http://127.0.0.1:5173/`).

Other available scripts:

```bash
npm run build     # Type-check with tsc -b and build production bundle to dist/
npm run preview   # Preview the production build on http://localhost:4173/
```

### Environment Variables

No environment variables or backend services are required. All portfolio configuration lives in `src/config/`, and visitor customizations / custom projects are stored locally in browser `localStorage`.

---

## 💻 Usage

### Controls & Interactions

| Input | Action |
|---|---|
| `W A S D` / `Arrow Keys` | Move character / Steer vehicle |
| `Shift` | Sprint |
| `Space` | Jump (on foot) / Brake (in vehicle) |
| `E` / `Enter` | Interact with nearby Project Pavilion, NPC, or Atelier |
| `1` / `2` / `3` | Summon & toggle driveable vehicles |
| `C` | Open Character Style & Outfit Atelier |
| `M` | Toggle Minimap & Teleport pins |
| **HUD `+ Add Project`** | Add, edit, or delete custom 3D Project Pavilions |

Mobile touch controls are also built in via [`MobileControls.tsx`](src/ui/MobileControls.tsx).

---

## 📁 Project Structure

```
Minecraft-/
├── public/
│   └── Mohammed_Bilal_A_Resume.pdf   # Downloadable resume asset
├── src/
│   ├── audio/
│   │   └── soundEngine.ts            # Procedural Web Audio synthesizer
│   ├── config/
│   │   ├── character.config.ts       # Archetypes, headgear, outfits, back gear
│   │   ├── profile.config.ts         # Developer profile, experience, education
│   │   ├── projects.config.ts        # Story chapters & custom pavilion slots
│   │   └── world.config.ts           # World coordinates, bridges, vehicle specs
│   ├── core/
│   │   ├── CameraRig.tsx             # Smooth follow & collision-aware camera
│   │   ├── cameraState.ts            # Shared camera state
│   │   ├── Experience.tsx            # Root R3F Canvas & Rapier Physics scene
│   │   └── PostProcessing.tsx        # Bloom & visual post-processing pipeline
│   ├── entities/
│   │   ├── npcs/NPCSystem.tsx        # Interactive NPC guides
│   │   ├── pavilions/ProjectPavilions.tsx
│   │   ├── player/PlayerController.tsx
│   │   ├── shared/VoxelCharacterModel.tsx
│   │   ├── vehicles/VehicleSystem.tsx
│   │   └── wardrobe/WardrobeBoutique.tsx
│   ├── store/
│   │   └── useWorldStore.ts          # Global Zustand store & localStorage sync
│   ├── textures/
│   │   ├── pbrTextures.ts            # Procedural PBR material maps
│   │   └── projectScreenRenderer.ts  # 640x360 animated pavilion screen renderer
│   ├── ui/
│   │   ├── ErrorBoundary.tsx
│   │   ├── HUD.tsx
│   │   ├── LoadingScreen.tsx
│   │   ├── MinimapTeleport.tsx
│   │   ├── MobileControls.tsx
│   │   ├── ProjectManagerModal.tsx
│   │   ├── ProjectModal.tsx
│   │   ├── ResumeStoryModal.tsx
│   │   └── VisitorOnboardingModal.tsx
│   ├── utils/
│   │   └── validation.ts             # Input & localStorage sanitization
│   ├── world/
│   │   ├── SakuraParticles.tsx
│   │   ├── SkyAtmosphere.tsx
│   │   ├── SpringFoliage.tsx
│   │   ├── SpringWater.tsx
│   │   └── Terrain.tsx
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## 🧪 Testing & Verification

There is currently no automated unit/E2E test suite configured in `package.json`. Verify TypeScript compilation and the Vite production bundle with:

```bash
npm run build
```

---

## 📦 Deployment

`npm run build` outputs static assets to `dist/`, which can be deployed directly to any static hosting provider (Vercel, Netlify, Cloudflare Pages, or GitHub Pages).

> **Note:** `vite.config.ts` excludes `@dimforge/rapier3d-compat` from Vite `optimizeDeps` and targets `esnext` for WASM compatibility.

---

## 🗺 Roadmap

- [x] Visitor onboarding gate & 6 customizable character archetypes
- [x] 6 interactive resume story chapters & 3D project pavilions
- [x] Sakura Style & Outfit Atelier with live mirror podiums
- [x] 3 driveable spring vehicles with seated character kinematics
- [x] Manual `+ Add Project` pavilion builder with `localStorage` persistence
- [ ] Automated unit and E2E browser tests
- [ ] Optional backend/cloud sync for shared custom pavilions

See [open issues](https://github.com/Bilalyzr/Minecraft-/issues) for upcoming ideas and bug reports.

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "feat: add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

No `LICENSE` file is currently included in this repository. Please contact the author for usage or licensing inquiries.

---

## 📬 Contact

**Mohammed Bilal A**: Full-Stack Software Developer • AI/ML & Web Systems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammedbilal-a)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MohammedBilalA)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:althafbilal1968@gmail.com)

Project Link: [https://github.com/Bilalyzr/Minecraft-](https://github.com/Bilalyzr/Minecraft-)

---

## 🙏 Acknowledgments

- [Three.js](https://threejs.org/) & [React Three Fiber](https://r3f.docs.pmnd.rs/)
- [Rapier Physics](https://rapier.rs/) (`@react-three/rapier`)
- [Drei](https://github.com/pmndrs/drei) & [Postprocessing](https://github.com/pmndrs/postprocessing)
- [Zustand](https://zustand-demo.pmnd.rs/), [Tailwind CSS](https://tailwindcss.com/), and [Lucide Icons](https://lucide.dev/)

<div align="center">

⭐ **If you found this useful, consider giving it a star!** ⭐

</div>
