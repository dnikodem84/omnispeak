# Omnispeak's game code on the Mega Drive / Genesis

This branch lets the game code of Keen 4, 5 and 6 be compiled for the 68000 of a Sega Mega Drive / Genesis. Everything it adds is between
`#ifdef CK_MD` and `#endif // CK_MD`; no line of Omnispeak is changed or taken away. Without `CK_MD` the program is the same as before, to the byte.

`CK_MD` is set by a separate project, a builder that makes a cartridge ROM from the user's own game files. That project has what is not here:

- the console's layer, in place of Omnispeak's `id_ca`, `id_in`, `id_mm`, `id_rf`, `id_sd`, `id_ti`, `id_vh` and `id_vl`: video planes, sprites, sound chips, pad, battery RAM, and the headers
  of the same names. `hint.h` is its line at the bottom of the screen that says what the buttons do;
- `vars.h`, the scripts in `data/` turned into constants and tables, so that there is nothing to look up by name on the console.

So this branch alone does not make a ROM.

What is different where `CK_MD` is set:

- The map is in ROM, with a list of changes in RAM: it is read and written through `CA_TileAtPos()` and `CA_SetTileAtPos()`, not through pointers into it.
- Actions are constant tables. What was written into them is kept beside them (`ck_noStick` in `ck_phys.c`).
- Caching, the debug keys, the file formats of saved games, and options for PC hardware are left out. Menus name the pad's buttons; there is one for them and one for cheats.
- Some things are smaller for 64 KB of work RAM, such as the number of stars in Keen 5's exploding galaxy.

`KEEN6_EARLY` is for version 1.0 and the 1991 demo of Keen 6, whose Keen climbs ledges by the numbers in his action table.
