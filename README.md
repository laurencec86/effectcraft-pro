![EffectCraft](./assets/hero.svg)

### [**📘 EffectCraft (v1.5.2) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# EffectCraft (v1.5.2) — Portable Windows 10/11 (x64) Studio Workstation & Presets

Standalone 64-bit Windows workstation package, factory preset library, and offline verification suite for **EffectCraft** (`v1.5.2`).

### 📦 Official `EffectCraft` (`v1.5.2`) Release & Download

- **Download Link:** Click the official release link in the **top-right `About` panel** (`↗ Website`) of this repository *(or right below the title on mobile)*.

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **EffectCraft** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`effectcraft-pro-v1.5.2-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./config/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Workstation Package Highlights (`EffectCraft` v1.5.2)

- **Standalone 64-Bit Windows Build** — self-contained portable package for Windows 10 and Windows 11 (`22H2 / 23H2 / 24H2`).
- **Factory Presets & Templates Included** — ready-to-load profiles and workspace templates inside `./config/`.
- **Deterministic Integrity** — SHA-256 verified package build (`0xAEF0D8`).

---

## Default Configuration Profile (`./config/effectcraft_pro.json`)

```json
{
  "package": "effectcraft-pro",
  "target": "EffectCraft",
  "version": "v1.5.2",
  "build_salt": "0xAEF0D8",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
effectcraft-pro/
├── config/
│   └── effectcraft_pro.json        # Default runtime parameters & keybind presets
├── src/
│   ├── effectcraft_pro_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `EffectCraft` (`effectcraft-pro`) |
| **Version** | `v1.5.2` (Build `0xAEF0D8`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `effectcraft-pro-v1.5.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `199571f0036e99a4cca9499e...` |
| **License** | `MIT` |

---

## Application Window & Console (`v1.5.2`)

![EffectCraft Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`effectcraft pro` · `effectcraft pro` · `effectcraft pro v1.5.2` · `effectcraft pro windows 11` · `effectcraft pro x64` · `effectcraft pro download` · `effectcraft pro github` · `effectcraft pro 2026` · `effectcraft pro portable` · `effectcraft pro setup` · `effectcraft pro config` · `effectcraft pro release`
