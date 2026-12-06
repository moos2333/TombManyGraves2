# TombManyGraves Continued 4.2.4

- Your items are always recoverable: if a grave cannot be placed or initialized, they are returned to you directly.
- Dying again before reclaiming your grave keeps your death list pointing at the original grave and creates no extra grave.
- Death lists are never absorbed into graves, so they cannot be lost or duplicated.
- Soulbound items, including Tinkers' Construct tools, stay with you and never enter a grave.
- Large stacks and stacks with custom capacity keep their exact counts.
- Friend lists are backed up and written atomically, so crashes and disk errors cannot erase them.
- Saves use UTF-8 with a legacy-charset fallback, keeping older inventories and configurations readable.
- Compatibility with Baubles-LTS, The Betweenlands, and other inventory mods is preserved.
- Graves are placed reliably at the death point, including in fluids and difficult terrain.
- Commands give clear feedback and work from consoles and command blocks.
- Save-file access is hardened against crafted command arguments.
- Overall performance has been improved.
