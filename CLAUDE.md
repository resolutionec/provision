# Project notes for Claude

The Pro-Vision Optical website is a single `index.html` with hash routes, a Three.js (r160) hand-built 3D model of Model A03039, and Lenis smooth scroll. It deploys via GitHub Pages from `main`.

**Read `docs/3d-configurator-guide.md` before touching the 3D model, materials, viewer or motion.** It records every setting and the mobile-rendering lessons:
- no `transmission` for crystal acetate;
- keep inlays ≥ 0.09 mm proud;
- camera near 8 / far 1200;
- logarithmic depth buffer;
- polygonOffset on metal.

**Default temple shape (apply to every new model unless the user says otherwise):**
- Side view: temples run nearly level from the hinge, bend down behind the ear, and the tip ends about level with the bottom of the lens.
- Top view: temples run straight back (no outward splay), then the last ~40–55 mm taper inward ~6 mm so the tips wrap behind the head and rest above the mastoid bone. Use a smooth quadratic onset, e.g. `wrap(u) = u>78 ? -6*((u-78)/58)**2 : 0` (u = mm back from the hinge, negative = inward), scaled to the temple length.

**Trace accuracy (every model, new or revised):** trace within 0.02 mm of one colorway reference photo, measured, not assumed. The lens edge is where the lens's color or clear area ends; a bevel outside it is built as a bevel. Study each photo darkened, stretched and by color strength before tracing; measure from untouched pixels. Where a photo can't support 0.02 mm, say which parts fall short and by how much. Method: `docs/TRACING-AND-TOLERANCES.md`.

**Default nose pad shape:** when the photos don't show it clearly, use the M3171 teardrop (about 5.9 × 12.0 × 1.05 mm, narrow top, fuller below, rounded edges). Position, angle, finish and mounting come from the frame's own photos.

**Callout camera views (every model, unless the user says otherwise):** when a part is selected on a product page, the model turns to that part's view. Bridge: straight on, `[0,0,1]`. Lens: 45° from the front-left with the near temple in view, `[-1,.12,1]`. The selected part is highlighted, lenses included (brass outline around the lens edge plus a soft glow). Directions are camera offsets from the model's centre in `VIEWS`, front = +z.

**No text on 3D renders:** no model number, size line, color code or printed brand name, in any color. Logo marks and engraved patterns stay.

Conventions:
- Fonts: League Spartan (headings) and Courier Prime (text). Cream `#f4f0e8` background. Light mode only.
- Default colourway: Bone / Gold. Frame + Metal options only; the lens is fixed to grey.
- Don't trace or copy other brands' frame designs. Pro-Vision's own designs are fine.
- Verify visual changes by rendering in headless Chrome (desktop 1280 and mobile 390) before publishing. Check for horizontal overflow.
- Test with the real fonts. The sandbox can't reach Google Fonts, so headless Chrome falls back to a stand-in typeface and text measurements (button centring, wraps, widths) come out wrong. Call `tools/test/real-fonts.js` on the page before `goto`, wait for `document.fonts.ready`, and confirm Courier Prime and League Spartan are in the loaded font list. See README › Testing.
- After each change: commit, push to `origin main`, and republish the claude.ai preview artifact.
