# TombManyGraves Continued 4.2.4

- Items are returned to the player when a grave cannot be placed, and stack counts are preserved.
- Death lists are retained across repeated deaths, keep pointing to the unreclaimed grave, and are excluded from grave contents.
- Soulbound items are kept on the player and excluded from graves.
- Friend-list writes are crash-safe, and saves remain compatible with older inventories and configs.
- Graves are placed at the death position, including in fluids.
- Commands work from consoles and command blocks, with restricted save-file access.
- Overall performance has been improved.
