# Saber Workshop

A browser-based 3D designer for modular, hollow-core saber hilts (working brand name TBD).

- Stack parts pommel → emitter, reorder, duplicate, recolor
- Design parts with grooves, ribs, flutes, knurling, panels, flares, tapers and notched emitters
- Live total length and blade-fit check (current collapsible blade needs a 205 mm cavity)
- **Copy recipe** → paste to Claude to get a verified, print-ready STL (joint, blade bore, pommel seat and emitter mouth are added during generation)

## Hosting
Static site (one `index.html`, three.js r128 from cdnjs). Served with GitHub Pages from the `main` branch root.
To use a custom domain: add it under Settings → Pages, then point a CNAME DNS record at `reedjeffreyr.github.io`.

## Not in this repo
The parts generator (Python: joints, conversion, verification) lives in a separate private repo.
