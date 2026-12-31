# Midnight Fuse animation sheet review

Source: release [To](https://github.com/Fadwym/Example/releases/tag/To)

The release archive has been extracted under `midnight-fuse-sheets/`. The original PNG files are preserved unchanged.

## Initial visual audit

- `nova/idle_grid_v3.png`: visually shows Nova in a 12-frame grid (4 columns × 3 rows).
- `nova/singRIGHT.png`: visually shows Nova in an 8-frame horizontal sequence.
- `nova/singLEFT.png`: is a four-direction reference/contact sheet labelled LEFT, DOWN, UP, RIGHT, not a LEFT-only animation strip.
- `nova/singDOWN.png`: visually shows Fizzgig, not Nova.
- `fizzgig/idle_grid.png`: visually shows Nova, not Fizzgig.
- `fizzgig/singLEFT.png`: visually shows Nova, not Fizzgig.

## Integration status

**Not ready for direct game integration yet.** The current folder labels do not consistently match the character shown in the PNGs, and at least one file is a multi-direction contact sheet rather than a single animation sequence. The archive is retained as source/reference material; no original art has been overwritten or silently renamed.

Before atlas generation, every sheet needs a full audit for character identity, direction, frame count, frame order, transparency/background, consistent frame dimensions, and foot-anchor alignment. In particular, preserve the project rule for LEFT/RIGHT: the body leans toward the named screen side while the head/gaze faces the opposite direction.
