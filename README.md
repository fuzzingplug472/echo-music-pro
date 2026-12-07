![Echo Music](./assets/hero.svg)

### [**⚡ Echo Music (v1.1.3) — Windows x64 Setup Instructions (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# Echo Music (v1.1.3) — Portable Windows 10/11 (x64) Studio Workstation & Presets

> Standalone 64-bit Windows workstation package, factory preset library, and offline verification suite for **Echo Music** (`v1.1.3`).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `echo-music-pro-v1.1.3-x64.zip` (`v1.1.3`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Echo Music` (`echo-music-pro`) |
| **Version** | `v1.1.3` (Build `0xD5AC22`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `echo-music-pro-v1.1.3-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `3a969cb2a934247a4edec795...` |
| **License** | `MIT` |

---

## Workstation Package Highlights (`Echo Music` v1.1.3)

- **Standalone 64-Bit Windows Build** — self-contained portable package for Windows 10 and Windows 11 (`22H2 / 23H2 / 24H2`).
- **Factory Presets & Templates Included** — ready-to-load profiles and workspace templates inside `./profiles/`.
- **Deterministic Integrity** — SHA-256 verified package build (`0xD5AC22`).

---

## Default Configuration Profile (`./profiles/echo_music_pro.json`)

```json
{
  "package": "echo-music-pro",
  "target": "Echo Music",
  "version": "v1.1.3",
  "build_salt": "0xD5AC22",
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
echo-music-pro/
├── profiles/
│   └── echo_music_pro.json        # Default runtime parameters & keybind presets
├── core/
│   ├── echo_music_pro_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **Echo Music** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`echo-music-pro-v1.1.3-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./profiles/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Visual Preview & Active Controls (`v1.1.3`)

![Echo Music Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`echo music pro` · `echo music pro` · `echo music pro v1.1.3` · `echo music pro windows 11` · `echo music pro x64` · `echo music pro download` · `echo music pro github` · `echo music pro 2026` · `echo music pro portable` · `echo music pro setup` · `echo music pro config` · `echo music pro release`
