# AV Viz

A self-contained visualiser for autonomous-vehicle perception at a four-way
intersection, rendered from an ego-vehicle viewpoint. One HTML file, no build
step, no dependencies, no network calls — open it in a browser and it runs.

## What it shows

A single HD-mapped intersection built from an explicit road-geometry model
rather than a background image:

- Right-hand traffic, two crossing roads (one along X, one along Z)
- All four approaches — eastbound, westbound, northbound, southbound — with
  lanes derived from the geometry rather than drawn by hand
- Turn paths as pairs of parallel bezier curves whose endpoints connect exactly
  to the lanes they join, so a turning trajectory lands where a real one would
- An ego vehicle leading the through lane
- A HUD and a legend for the rendered layers

The road geometry is a single source of truth in the file: lanes, stop lines and
turn paths are all computed from it, so changing the intersection means changing
one block rather than editing every drawn element.

## Run

```bash
open index.html
```

That is the whole setup. An earlier version drew an OpenStreetMap base layer
underneath; it was removed so the view depends on nothing external and renders
identically offline.

## Scope

This is a viewer, not a perception stack — it draws geometry and trajectories,
it does not detect or track anything. The perception work it was built to
visualise lives in a separate project.

## Licence

MIT — see `LICENSE`.
