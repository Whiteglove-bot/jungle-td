# 🌴 Jungle Tower Defense - 3D Scene Demo

An interactive 3D tower defense scene built with **Three.js** — procedurally generated terrain, three unique tower types, enemy AI, and a jungle camouflage aesthetic.

> **Zero setup** — just open `td-jungle-map.html` in any modern browser.

## 🏰 Towers

| Tower | Attack Style | Hit Effect |
|-------|-------------|------------|
| **Energy Cannon** | Charge → homing energy bolt | Cyan shockwave + energy debris |
| **Missile Launcher** | Smoke launch → tracking missile | Fireball + smoke + **ground crater** |
| **Tesla Tower** | Forked lightning chain | Blue-white arc + **dark energy cloud** |

## 🕷️ Enemy

Mechanical jungle spider with 15+ articulated parts, 6 walking legs, glowing eyes.

## 🎮 Controls

| Action | Input |
|--------|-------|
| Rotate | Mouse drag |
| Zoom | Scroll wheel |
| Fire | `F` / `Space` |

All towers auto-target and fire automatically.

## 🚀 Usage

```
git clone <your-repo-url>
cd jungle-td
# Open td-jungle-map.html in your browser
```

No server, no npm, no build step.

## Tech

- **Three.js r128** (ES modules via ImportMap)
- Procedural textures (canvas 2D)
- Vertex-colored terrain with height sampling
- Geometric primitives only — no external assets
