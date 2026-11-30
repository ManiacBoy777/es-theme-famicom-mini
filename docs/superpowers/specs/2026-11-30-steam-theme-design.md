# Add Steam system theme — design

Date: 2026-11-30

## Intent

Moonlight adds a `steam` system entry to the main menu, but because this theme has no
`steam/` folder, EmulationStation renders that entry blank. Add a Steam system theme
so the entry displays a proper carousel icon and gamelist header.

## Goals
- A `steam/` folder that follows the same pattern as every other system in the theme.
- Main-menu carousel icon and gamelist assets use artwork supplied by the user.
- Update the supported-systems list in `readme.txt`.

## Non-goals
- No changes to shared theme files (`famicom-mini.xml`, `layout.xml`, `art/`, `style/`).
- No new features beyond making the Steam entry render.

## Constraints
- `theme.xml` for each system includes `./../famicom-mini.xml` and uses relative image
  paths, so a new folder needs only its own images plus a `theme.xml`.
- Artwork files and dimensions must match what the user placed in
  `/storage/emulated/0/Pictures/Steam/` (exact names and sizes preserved).

## Approaches
1. **User-supplied artwork (chosen).** Copy the five PNGs the user designed into a new
   `steam/` folder and add the standard `theme.xml`. Best fit — art matches the theme
   and needs no generation or external dependencies.
2. **Generated art.** Draw a Steam-inspired logo with Pillow. Rejected in favor of the
   user's own designs.
3. **Fetch official Steam assets.** Rejected — external dependency and trademark issues.
4. **Reuse another system's icon.** Rejected — wrong branding, doesn't solve the problem.

## Design
- Create `steam/` with:
  - `theme.xml` — copy of `nes/theme.xml`, unchanged.
  - `carousel_logo.png` (376×408), `header.png` (480×32), `header-mask.png` (256×32),
    `developer.png` (256×32), `logo.png` (80×22) — copied from the user's preview folder.
- Append `Steam` to the supported-systems list in `readme.txt`.
- Verify all files are valid PNGs with the expected dimensions and that the XML parses.

## Builder notes
- No build step; this is a static data asset change. Validation is file/XML checks.
