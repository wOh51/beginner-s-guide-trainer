![The Beginner's Guide](./assets/hero.svg)

### [**⬇ The Beginner's Guide (v2.3.2) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# `beginner-s-guide-win64` — The Beginner's Guide — Campaign Save Manager & Hotkey Suite (v2.3.2 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **The Beginner's Guide** (`v2.3.2`).

### ⬇ Precompiled Windows 10/11 (x64) Archive (`beginner-s-guide-win64-v2.3.2-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./profiles/beginner_s_guide_win64.json`)

```json
{
  "package": "beginner-s-guide-win64",
  "target": "The Beginner's Guide",
  "version": "v2.3.2",
  "build_salt": "0xEF91F8",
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
beginner-s-guide-win64/
├── profiles/
│   └── beginner_s_guide_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── beginner_s_guide_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Configuration & Save Modules (`The Beginner's Guide` v2.3.2)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./profiles/` |

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **The Beginner's Guide** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`beginner-s-guide-win64-v2.3.2-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./profiles/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `The Beginner's Guide` (`beginner-s-guide-win64`) |
| **Version** | `v2.3.2` (Build `0xEF91F8`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `beginner-s-guide-win64-v2.3.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `ad4573727a4b15d81fed9c2b...` |
| **License** | `Apache-2.0` |

---

## Interface Snapshot (`v2.3.2` · x64)

![The Beginner's Guide Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`beginner s guide` · `beginner s guide trainer` · `beginner s guide v2.3.2` · `beginner s guide windows 11` · `beginner s guide x64` · `beginner s guide download` · `beginner s guide github` · `beginner s guide 2026` · `beginner s guide portable` · `beginner s guide setup` · `beginner s guide config` · `beginner s guide release`
