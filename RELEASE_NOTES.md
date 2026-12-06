# TombManyGraves Continued 4.2.4

- Items are returned to the player when a grave cannot be placed, and stack counts are preserved.
- Death lists are retained across repeated deaths, keep pointing to the unreclaimed grave, and are excluded from grave contents.
- Friend-list writes are crash-safe, and legacy-encoded saves are read correctly.
- Grave placement stays near the death point when fluid ascent finds no valid spot.
- Commands work from consoles and command blocks, with restricted save-file access.
- Overall performance has been improved.
