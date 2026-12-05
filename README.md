# Hi, I'm enoa2014

Independent developer and creative technologist building **interactive 3D web experiences**, **local-first knowledge tools**, and **multimodal AI production pipelines**.

## Featured Projects

### [Single-Image VRM](https://github.com/enoa2014/single-image-vrm) · [Live Demo](https://enoa2014.github.io/single-image-vrm/)
Turn a single 2D background image into a real-time, walkable 3D WebGL scene with a controllable VRM avatar.
- **Tech:** Three.js, `@pixiv/three-vrm`, Microsoft MoGe-2 monocular depth estimation, RANSAC ground-plane fitting, A* pathfinding, `camera.setViewOffset` zero-parallax follow rig, and image-aware shadow lighting.
- Supports both **MoGe-2 auto-calibrated depth meshes** (`?scene=yard`) and **hand-calibrated proxy geometry** (`?scene=hand`).

| Live WebGL Scene | MoGe-2 Depth Mesh & Walkable Grid (`G`) |
|---|---|
| [![Single-Image VRM Demo](https://raw.githubusercontent.com/enoa2014/single-image-vrm/main/docs/preview-demo.jpg)](https://enoa2014.github.io/single-image-vrm/) | [![MoGe-2 Depth Mesh](https://raw.githubusercontent.com/enoa2014/single-image-vrm/main/docs/preview-depth-mesh.jpg)](https://enoa2014.github.io/single-image-vrm/) |

### [3D Paper Pop-Up Bookshelf](https://books.416955676.xyz) (Live WebGL PWA · 82+ Books · EN/CN)
Data-driven 3D paper-craft pop-up books in the browser — interactive pull-tabs, folding spreads, WebAudio procedural foley synthesis, synchronized word-level narration, and custom drawing projected onto 3D paper cutouts.
- **Tech:** Three.js, WebAudio API, zero-build ES modules, Cloudflare Pages.

[![3D Paper Pop-Up Bookshelf Live](assets/popup-books-preview.jpg)](https://books.416955676.xyz)

### [Reading Garden V3](https://github.com/enoa2014/reading-garden-v3)
Zero-build, configuration-driven interactive reading platform with a companion local authoring studio.
- **Tech:** Vanilla ES modules, IndexedDB auto-recovery snapshots, multi-viewport live preview, and an optional local LLM + image-generation assistant for automated text analysis and module scaffolding.

### [Roberts Rules Masterclass](https://github.com/enoa2014/roberts-rules-masterclass)
Full-stack web learning and interactive classroom platform built around Robert's Rules of Order, featuring role-based workflows, discussion governance, Docker Compose deployment, and Playwright E2E coverage.

### [Tongxinyuan Community Platform](https://github.com/enoa2014/tongxinyuan-community)
Open-source digital community support platform (Next.js 15 + Docker) for nonprofit organizations serving families of children seeking cross-city medical care.

## Also Building (Private R&D)

- **Paper Studio V2:** Modular multi-format interactive content engine (`PlayerContract` / `WidgetContract` / content-addressed media pipeline) with dual Web + 720p MP4 delivery.
- **Obsidian Knowledge Atlas:** Local-first knowledge graph workbench built on Node 24 `node:sqlite` + FTS5, 5 interactive 2D/3D graph layouts (G6, ECharts, WebGL), and Tauri 2.
- **AI-Native Creative Workflows:** Exploring agentic coding and multimodal generation across WebGL scenes, interactive storytelling, and voice/audio pipelines.

## Core Stack

`TypeScript` · `JavaScript` · `Python` · `Three.js / WebGL` · `VRM` · `Next.js` · `Vite` · `Node.js` · `SQLite / FTS5` · `Tauri` · `Cloudflare Pages` · `Docker`
