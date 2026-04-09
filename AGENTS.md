# DESKTOP-APPS

**Generated:** 2026-03-31
**Source:** codeberg.org/euro_Office/desktop-apps (fork of ONLYOFFICE/desktop-apps)
**Files:** ~2.9k | **License:** AGPL-3.0

## OVERVIEW

Desktop application resources — localization strings, icons, and branding assets for the ONLYOFFICE Desktop Editors.

## STRUCTURE

```
desktop-apps/
├── CMakeLists.txt           # CMake build config
├── (localization)/          # .strings files (~781) for i18n
├── (icons)/                 # SVG (~255) and PNG (~243) assets
└── (branding)/              # Application branding resources
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| Localization strings | `.strings` files | Per-language translation files |
| Application icons | `*.svg`, `*.png` | ~500 icon/image files |
| Build config | `CMakeLists.txt` | CMake-based |

## CONVENTIONS

- Primarily a resource repo — NOT C++ code
- The actual C++ desktop editor code lives in `desktop-sdk/`, not here
- Build via CMake

## ANTI-PATTERNS

- NEVER add C++ source code here — it belongs in desktop-sdk/
- NEVER hardcode strings — always use .strings localization files

## NOTES

- Depends on desktop-sdk/ which depends on core/
- Most files are resources (localization, icons, images)
