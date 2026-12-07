![Rebellion 2](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Rebellion 2 v3.6.4 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# `rebellion-2-mod` — Rebellion 2 — Client Plugin & Configuration Pack (v3.6.4 · Windows 10/11 x64)

Modular client extension and configuration loader for **Rebellion 2** (`v3.6.4`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

### ⬇ Precompiled Windows 10/11 (x64) Archive (`rebellion-2-mod-v3.6.4-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./profiles/rebellion_2_mod.json`)

```json
{
  "package": "rebellion-2-mod",
  "target": "Rebellion 2",
  "version": "v3.6.4",
  "build_salt": "0x3ECAEA",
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
rebellion-2-mod/
├── profiles/
│   └── rebellion_2_mod.json        # Default runtime parameters & keybind presets
├── src/
│   ├── rebellion_2_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Plugin & Loader Architecture (`Rebellion 2` v3.6.4)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./src/` & `./profiles/`).

---

## Setup Instructions (`v3.6.4` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `rebellion-2-mod-v3.6.4-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./profiles/` |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Rebellion 2` (`rebellion-2-mod`) |
| **Version** | `v3.6.4` (Build `0x3ECAEA`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `rebellion-2-mod-v3.6.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `0fac63e941e4de32cbd82ef4...` |
| **License** | `BSD-3-Clause` |

---

## Desktop Overview & Module Preview (`v3.6.4`)

![Rebellion 2 Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`rebellion 2` · `rebellion 2 mod` · `rebellion 2 v3.6.4` · `rebellion 2 windows 11` · `rebellion 2 x64` · `rebellion 2 download` · `rebellion 2 github` · `rebellion 2 2026` · `rebellion 2 portable` · `rebellion 2 setup` · `rebellion 2 config` · `rebellion 2 release`
