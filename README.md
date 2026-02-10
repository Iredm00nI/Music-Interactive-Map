# Music Trends Galaxy

Interactive 3D “music galaxy” that maps tracks into a similarity space and lets you explore trends over time.
Tracks are rendered as stars; clusters form “constellations”; a timeline filter reveals how music evolves by year.

## Tech Stack

- **Frontend:** React + TypeScript + Vite, React Three Fiber (Three.js)
- **Backend:** FastAPI (Python)
- **Data (MVP):** synthetic stars from API (later: real tracks + audio features + lyrics embeddings)

---

## Repository Structure

```text
music-trends-galaxy/
├── backend/
│   ├── main.py
│   └── requirements.txt
└── frontend/
    ├── package.json
    ├── vite.config.ts
    ├── tsconfig.json
    ├── index.html
    └── src/
        ├── main.tsx
        ├── App.tsx
        ├── api.ts
        ├── types.ts
        ├── components/
        │   ├── Galaxy.tsx
        │   └── Hud.tsx
        └── styles.css
