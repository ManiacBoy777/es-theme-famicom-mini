# Add Steam system theme Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make Moonlight's `steam` main-menu entry render with proper artwork by adding a `steam/` system theme folder.

**Architecture:** EmulationStation themes are static XML + PNG assets. Each system folder has a `theme.xml` that includes the shared `famicom-mini.xml` and references images by relative path. The Steam entry needs the same five images every other system ships plus a copied `theme.xml`; no shared files change.

**Tech Stack:** EmulationStation theme XML, PNG images, git.

**Spec:** `docs/superpowers/specs/2026-11-30-steam-theme-design.md`

## Global Constraints

- Artwork must come verbatim from `/storage/emulated/0/Pictures/Steam/` with exact names and dimensions preserved.
- `theme.xml` must be identical to `nes/theme.xml` (relative paths only).
- No changes to `famicom-mini.xml`, `layout.xml`, `art/`, `style/`, or `layouts/`.

## Review Focus

- A missing or misnamed image file would leave the Steam entry partially blank — verify all five expected filenames exist in `steam/` after copying.
- Wrong image dimensions could distort the carousel or header — verify dimensions match the source files exactly.
- Malformed XML would break theme parsing — verify `steam/theme.xml` parses.
- The supported-systems list in `readme.txt` would be stale — verify `Steam` appears in it.

---

### Task 1: Add steam system theme folder

**Files:**
- Create: `steam/theme.xml`
- Create: `steam/carousel_logo.png`
- Create: `steam/header.png`
- Create: `steam/header-mask.png`
- Create: `steam/developer.png`
- Create: `steam/logo.png`
- Modify: `readme.txt` (supported-systems list)

- [ ] **Step 1: Create `steam/` and copy the user-supplied artwork**

```bash
mkdir -p steam
cp /storage/emulated/0/Pictures/Steam/carousel_logo.png steam/carousel_logo.png
cp /storage/emulated/0/Pictures/Steam/header.png steam/header.png
cp /storage/emulated/0/Pictures/Steam/header-mask.png steam/header-mask.png
cp /storage/emulated/0/Pictures/Steam/developer.png steam/developer.png
cp /storage/emulated/0/Pictures/Steam/logo.png steam/logo.png
```

- [ ] **Step 2: Create `steam/theme.xml`**

Copy `nes/theme.xml` to `steam/theme.xml` unchanged. It contains only relative references (`./carousel_logo.png`, `./header.png`, `./header-mask.png`, `./developer.png`, `./logo.png`) and `./../famicom-mini.xml`, so no edits are needed.

- [ ] **Step 3: Add `Steam` to the supported-systems list in `readme.txt`**

Append `Steam` as a new line at the end of the "Currently this theme supports:" list (after `Sega 32x`).

- [ ] **Step 4: Verify files and XML**

```bash
python3 - <<'EOF'
import struct, xml.etree.ElementTree as ET
from pathlib import Path
expected = {
    'carousel_logo.png': (376, 408),
    'header.png': (480, 32),
    'header-mask.png': (256, 32),
    'developer.png': (256, 32),
    'logo.png': (80, 22),
}
for name, dims in expected.items():
    p = Path('steam') / name
    assert p.is_file(), f'missing {p}'
    data = p.read_bytes()[:24]
    assert data[:8] == b'\x89PNG\r\n\x1a\n', f'{p} is not a PNG'
    assert struct.unpack('>II', data[16:24]) == dims, f'{p} has wrong dimensions'
ET.parse('steam/theme.xml')
assert 'Steam' in Path('readme.txt').read_text().split('Currently this theme supports:')[1].split('Thanks to')[0]
print('OK')
EOF
```

Expected: `OK`

- [ ] **Step 5: Commit**

```bash
git add steam/ readme.txt docs/superpowers/specs/2026-11-30-steam-theme-design.md docs/superpowers/plans/2026-11-30-steam-theme.md
git commit -m "Add Steam system theme for Moonlight entries"
```
