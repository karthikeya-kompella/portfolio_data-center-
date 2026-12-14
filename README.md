# 3D Data Center Portfolio

My portfolio reimagined as a **3D data center** you scroll through: each
server rack is a project, each room a part of my profile. Built with
Three.js and GSAP.

---

## The Experience

1. **Boot screen** — "Initializing racks & cooling aisles…"
2. **Entrance hall** — who I am: AI, backend engineering and data systems
3. **The corridor** — scrolling moves the camera down an aisle of server racks
4. **Racks = projects** — click a rack to open a panel with the project's
   status, progress, architecture and tech stack
5. **Role rooms** — Data Analyst, ML Engineer, Data Scientist, AI & Backend
   Developer, each grouping the projects that fit that role

Projects inside include KRAG, IP-SAKTI Sahayak, NeuroRAG, Trading Copilot,
Customer Churn Prediction, Fake Review Detection, karthikeya-agent, the
weather dashboard and more.

## Tech Stack

| | |
|---|---|
| 3D rendering | Three.js r128 (WebGL, `PerspectiveCamera`) |
| Clicking racks | Three.js `Raycaster` (mouse → 3D object picking) |
| Scroll animation | GSAP 3 + ScrollTrigger (camera path tied to scroll) |
| Everything else | Single HTML file, vanilla JavaScript, CSS |

## How It Works

- The scene (floor, racks, lights, cooling aisles) is built in code from
  simple geometries — no 3D model files to download.
- **ScrollTrigger** maps scroll position to a point on the camera's path, so
  scrolling feels like walking through the hall.
- A **raycaster** casts a ray from the camera through the mouse position each
  click; the first rack it hits opens that project's panel.

## Run Locally

```bash
git clone https://github.com/karthikeya-kompella/portfolio_data-center-.git
cd portfolio_data-center-
python -m http.server 8000
```

Open http://localhost:8000 in a browser with WebGL enabled (any modern browser).

## Related

- [Portfolio](https://github.com/karthikeya-kompella/portfolio) — the main 2D portfolio site

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
