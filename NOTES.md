# Notes

## Status, 2026-12-25

| | Functions | Bytes | Matching |
|---|---|---|---|
| the game's own code, 43 files | 458 | 601,684 | **458** |
| unoptimised, 16 files | 105 | 291,340 | 105 |
| optimised, 27 files | 353 | 310,344 | 353 |

How far the American source goes, untouched: 367 functions match (325,920 bytes), and three files don't compile. With the declarations of two names changed it is 395 (357,252 bytes).

- The two names are FRONT_A_DrawSelectForPause, which has a parameter here, and SAVEGAME_MemoryCardMessages, which is longer.
- All 1,186 variables of the game's files (974,561 bytes) and all constants are there. A 44th file, front2.c, has only variables.
- `rules` has no [match] finding and 175 advisory ones: 154 of locals that the debug info doesn't have (R7, see "Names that aren't in this debug info"), 11 of odd statements (R17), 2 of single instructions (R18),
  4 of enumerations that belong to one file and that nothing in it needs (R5), and 4 of prototypes (R25). Those last ones aren't wrong: a structure passed by value arrives as an address in a register, and `rules` overlooks its record.
- Mistakes planted in the finished `src/` (`mutate -s src -n 2`, with `-r 51202` and with `-r 81`): 1,406 tried, 180 of them not compiled, 1,216 noticed and 10 not. A change that breaks the compiling takes the others of its file with it, so a few changes account for the 180.
  The 10 stand in eight places. Each was read, and none is a hole:
  - EFFECTS_car_damage, three times: a number in the calculation of values that nothing reads. The compiler leaves it out.
  - SCRIPT_loadscript, two places: `2 / 0` for `1 / 0`. Only the test for the zero is left of it.
  - OVERLAYS_MissionOverScreen: `b = 129` for `b = 128`. Nothing reads b behind it.
  - PEDEST_checkpeds: `sort = 1` for `sort = 0`, a count that nothing reads.
  - SS_CreateMaterial3D: another first value for texture_id, which is set again before it is read.
  - YAKUZA_collidedimsums: two `case 4:` labels of different switches exchanged, which changes nothing.
  - VEH_init_defaults: `sizeof(active_checkpoint)` for `sizeof(VEH_NCARS)`, which has the same size.

## The two releases

The American release is in [wreckless-usa-decomp](https://github.com/lemiur/wreckless-usa-decomp).

| | USA (SLUS_204.31, 2002-09-09) | Europe (SLES_512.02, 2002-09-11) | |
|---|---|---|---|
| source files with functions | 43 | 43 | the same |
| functions | 458 | 458 | the same, in the same order; none new, none gone |
| bytes of code | 598,008 | 601,684 | 39 functions have another length |
| prototypes | | | one changed: FRONT_A_DrawSelectForPause got `u_char triangle` |
| variables | 1,184 | 1,186 | new: `spellings` (font.c), `save_game_is_corrupt` (frontend.c) |
| lengths of variables | | | SAVEGAME_MemoryCardMessages has 400 bytes for a message, not 250 |
| types | 737 | 738 | new: `_spell_struc`. `constants.h` is the same |

63 functions differ. Some stand in more than one row:

| What changed | Functions |
|---|---|
| **256 lines for a field, 512 for the picture, instead of 224 and 448:** positions and sizes | CAMERA_TakePhotos, FILTERS_ApplyFilters, BLUR_BlurInit, LENS_MakeSun2D, LENS_GetVectorFromSunToScreen, LENS_DrawShape, LENS_DrawScreenFade, OVERLAYS_Init, OVERLAYS_NuRndrRectUV2di_480, OVERLAYS_NuRndrRectUV2di_480_Rot, OVERLAYS_DrawPositionsOfOtherObjects, SS_NuRndrRectUV2di, SS_NuRndrRectUV2di_480, SS_NuRndrRect2di_480, FRONT_A_DrawBorders, LOAD_DrawDotsForStartOfGame, LOAD_DrawDotsForStartOfGame2; main, MULTI_Running, FRONTEND_FrontEnd (20) |
| **50 frames in a second instead of 60:** counts of frames, 5/6 of the American ones | main, FRONTEND_FrontEnd, INGAME_InGame, SCRIPT_main, MULTI_Running, OVER_2_CalculatePerformanceUnlockGoodies, OVERLAYS_drawlargeclock, OVERLAYS_DrawClock, CAR_Draw_Car, VEH_proc_visible_cars, ROCKET_move, PEDEST_carmoveped, PEDEST_moveped, PEDEST_drawpeds, PEDEST_dive, PEDEST_avoidcar, PEDEST_carhit, YAKUZA_main, YAKUZA_getpossplinepoint, YAKUZA_procyaks, YAKUZA_rockethitdimsum, YAKUZA_collidedimsums (22) |
| **The speed of the cars at 50 frames:** see below | CAR_Calculate_Car_Forces_And_Position_Wheels, CAR_From_Forces_Move_and_Collide_Car, CAR_Move_on_and_collide, CAR_Init_Player_Car, VEH_process_primcars, YAKUZA_movesimple, YAKUZA_moveyak, YAKUZA_procyaks (8) |
| **Languages:** the choice at the start, films in three folders, British words, places and sizes for the longer texts | main, LOAD_Load_Frontend_Specific, LOAD_MissionIntro, LOAD_DrawFlashingPolyForLoading, LOAD_DrawDotsForStartOfGame, FONT_load_language_file, FRONT_A_DrawScenarioScreen, FRONT_A_ToUnlockCar, FRONT_A_DrawCarSelectFeatures, FRONT_A_DrawCheatsMenu, FRONT_A_DrawButtons, FRONT_A_DrawSelectForPause, FRONTEND_FrontEnd, INGAME_InGame, OVER_2_CalculatePerformanceUnlockGoodies (15) |
| **Repairs and other behaviour:** see below | FRONTEND_FrontEnd, INGAME_InGame, main, OVERLAYS_MissionOverScreen, OVERLAYS_DrawMap, ROCKET_move, MULTI_Running, SCRIPT_main, PEDEST_dive, PEDEST_avoidcar, PEDEST_carhit (11) |
| **Only a name, a version or a line number** | REPLAY_load_data_for_demo (.pdm for .dem), SAVEGAME_Init (BESLES-51202), SCRIPT_compile and SCRIPT_loadscript (version 655 for 653), PEDEST_loadgfxobj (5) |

**The speed.** PAL_SPEED_FRIG (1.0f), PAL_SPEED_FRIG_TWO (1.2f) and PAL_SPEED_FRIG_TWO_Y (1.0f) are in both releases, but only this one uses them. A car moves on by 1.2 times its velocity in a frame, but not in its height; the way of a wheel since the last frame is multiplied by 0.83333f again; the torque around the upright axis is 1.2 times as large.
The bounce off a wall is 1.2 times smaller, and a wall damages a car from a squared speed of 1.2 on, not 1.0. Nothing uses the two PAL_ALONG_VEL_INCREMENT here either.

**The languages.** The American release sets `language = 0`. Here main calls LANG_LanguageSelect, which the American one has, too, but never calls. The films are in `MPEG\ENGLISH`, `\FRENCH` and `\GERMAN` instead of `MPEG\NTSC`, and the menus' pictures in `FE.DAT` instead of `FE_USA.DAT`.
FONT_load_language_file puts British words for American ones while it loads the texts: armoured, organised, centre (`spellings`).

**Repairs and other behaviour:**

- *The menus:* a damaged older game on the memory card can be replaced (`save_game_is_corrupt`); after a success the message stays for 150 frames; the questions about loading and saving start with "no" each time; the car menu for two players starts with the first car of the left column.
- *A pad that is pulled out:* the mission only pauses while it is running, a page of the pause menu that is open stays, and with two players the second one gets the menu when the first one's pad is missing.
- *Adrenaline* can't start while the player has no control, and ends then and at the end of a mission. *Rockets* can't be fired without control either.
- *A new start of a mission* from the page with the results also prepares a new recording and its random numbers, and resets the flags of the loading thread, as the other two restarts do (INGAME_InGame).
- *The map* in mission A8, easy and hard, stops at the edge of its picture and gets dark there.
- *Pedestrians* cry out only when they are active ones (`inactivelist` 1). The counter for the cries is raised in one place for all kinds.
- *Capture the flag:* the text over the car that has the flag isn't shown before the start.
- *Script command 226* gives the pressure on the cross button; in the American release it gives the buttons of a mask.

**Tables with other contents:** the times in `replay_modes` (250 and 500 for 300 and 600), `gv` (1.0f for 0.88f), `outerfollowtime` (250 for 300), `pad_boot_clock` (150 for 180), `german_position_string` ("1 " for "1."), and the values for the medals of B7 hard and bonus in `mission_success_levels`.

**The source needed no form that the American one doesn't have.** All differences are plain statements, numbers, texts and tables.

## The July build

Some comments and notes speak of "July's build". That is a European build of the game of 25 July 2002, seven weeks older than this release. It was compiled from the same source files, all of them unoptimised, and it has debug info as well. It served as evidence for this decompilation, and **isn't part of this repository**; nothing here needs it.

- An optimised function doesn't show how its statements were written, but the unoptimised one does. So July's functions gave the first version of the 27 optimised files of the American release, from which this source started.
- It is evidence for the form of a statement and for the names of locals. It is no evidence for numbers, conditions and calls: those come from this release.
- 432 of the 458 functions exist there.

## Odd forms

The American release has the same ones, because the same functions have the same instructions there. Each stands only where the instructions show it. Each was taken out again by itself, with ordinary code in its place; the numbers say how many instructions then differ.

1. **`if (0) { code }`** in FRONTEND_FrontEnd, four times: the original jumps over code that nothing else reaches (its lines 335, 343, 350 and 357). Without them 61 of 8,582 instructions differ.
2. **`(VARIPTR) (void *) p`,** a cast to nu2's union of pointers, which is GNU C, for arguments such as the end of the buffer in NuGScnRead: 175 places in load.c, data.c, thread.c, car_def.c, pedest.c, spline.c, veh.c and yakuza.c. The original adds the size in one register and copies the sum to another before the call.
   A local for the union would be recorded in July's build, and there is none. With a plain pointer 574 instructions differ in car_def.c, 137 in data.c, 512 in load.c and 25 in thread.c. The 11 places in the other four files would match without the cast, but the function has one prototype.
3. **`BREAKPOINT()`** in LOAD_Load_Ingame_Specific: a `break` instruction behind the message about too many templates (8 of 2,464).
4. **`unicodename` in SAVEGAME_Init as a list of bytes,** full-width letters in Shift-JIS: the original copies all 68 bytes, and a text gives a shorter copy (18 of 273).
5. **Statements without a result** that July's build shows and that this release's bytes need: `lp = 1 / 0;` in SCRIPT_add_define, of which the test for the zero is left (8 of 35); `tmp` in SCRIPT_loadscript (24 of 101); `num_of_spline_points` in DRAW_SplineAndTerrain (176 of 529); two empty tests of debug_menu in INGAME_InGame, of which
   only a `lui` each is left (8 and 5 of 3,826); dx to tz in EFFECTS_car_damage (22 of 237); `sort = 0;` in PEDEST_checkpeds (9 of 488). What July shows and the bytes don't need is left out.
6. **`(char *) (LOAD_RawFileOffset[n].start + (int) FE_scene_buffer)`,** 120 times in LOAD_Load_Frontend_Specific: the sum of a pointer and an int gives the other order of loads (501 of 2,519). The original may have had a macro.
7. **A member assigned to itself,** four times in main.c (`pad0->paddata = pad0->paddata;` and the like): the original loads and stores the same place (6 to 10 of 1,551 each).
8. **`PED_global_id &= 0xFFFF;`** on an unsigned short, once each in PEDEST_dive, PEDEST_avoidcar and PEDEST_carhit, and the same with COL_global_id in coll_obj.c. The original stores the counter a second time, on the line of the test behind it. Without the statement 3 of 263, 3 of 415 and 12 of 182 instructions differ in the three, and 13 of 681 in COLL_OBJ_collide.
   `x = x` gives the same bytes; a conditional expression, an `else`, `% 65535` and `>= 0xFFFF` don't. The second store is certain, its spelling isn't.
9. **CAR_Init_A_Vehicle_Structure** (car.c): `if (i == 100) { exit(0); }`, which is never true, and a loop with `i < 0`, which has no round. They leave no instruction here, but July has the code of both, and without them 55 and 4 of 569 instructions differ.
10. **CAR_Init_Player_Car** (car_def.c): default_shunt_ability is set twice for two of the cars, and both arms of an `if (i < TAXI_R)` set it to the same value. July has the code of all three. Without the test 609 of the 12,461 instructions differ, without the first values 586. One of those two would do for the bytes, but July has both.
11. **CAR_Generate_Collisions_Forces_Between_Two_Cars** (car.c): proportion_of_force_to_car_1 is set to 2.0f for the player on foot, and both branches behind it set it again. July has the code for it, and without it 29 of 477 instructions differ here.
12. **`SIN16(angle)`, `COS16(angle)`** for the table of the sine, and **`COLOUR32(r, g, b, a)`** for colours that aren't constant, are macros of ours. The original had macros of the kind, or wrote the masks out each time: in INGAME_InGame the alpha of two texts is always 0x80 and still goes through them. With `0x80000000 | ...` in its place
    161 of the 3,826 instructions differ.
13. **`ExitHandler()`** at the end of VBlankStartHandler: `sync.l` and `ei`, which C can't give, stand on one line. The name is that of Sony's eekernel.h; that the original used it is likely.

## Names that aren't in this debug info

The compiler leaves no record of a local that it got rid of, so 154 locals of the optimised files aren't in this release's debug info. July's build records 147 of them, under the same name in the same function. The other seven have names of ours: `val` in pedestrand, scriptrand and yakuzarand, after the one in SSRandFloat;
`mins`, `secs` and `digit` in OVERLAYS_drawlargeclock, a function that July doesn't have; and `n`, the counter of a loop in FONT_load_language_file that is new in this release. `rules` lists all of them as advisory (R7).

## The debug info

- **Source names.** The compiler was given preprocessed files, so the first record of each unit is a temporary name (`.i`). The real name comes from the first N_SOL record.
- **Folders.** The game was compiled in `C:\TWL_PS2\DRIVE`, with `code\`. `game_source` in `tools/game.h` and in `tools/stabs.py` takes that prefix away.
- **nu2** left the names of its functions and all of its types, because the game's files include its headers. Its prototypes aren't recorded. `include/library.h` has those that the game needs, from the registers that the calls fill. Its functions are in `named/nu2`; some of them follow the version in *LEGO Star Wars* (2005), decompiled by TheCloakedCoder with the later compiler 2.95.3, where the order of statements and the loops are the same.

## Another game

- **[The Weakest Link](https://github.com/lemiur/weakest-link-europe-decomp)** (2001) is the same studio's. 23 functions have the same names there, besides main. Compared with July's unoptimised code, seven have the same instructions: SS_InitObject, SS_DrawObject_NoLight, SS_CreateMaterial, SS_NuRndrRect2di, FONT_WriteStringCol, FONT_WriteStringFlash
  and FONT_WriteStringNumberFlash. They are in extra.c and font.c there, in stealth.c and font.c here.
- **The movie player** of Sony's samples, which The Weakest Link has, isn't in this game's code. SS_PlayMPEG calls nu2's.

## The compiler

**It is SN Systems' GCC, "2.9-ee-991111b/r4"**, a Windows program. Two things say so:

- The debug info of the executable has the text `GNU as v2.9-ee-991111b`, in the records of main.c. SN's `as.exe` carries that text. The assemblers of Sony's 2.9-990721, 2.9-991111, 2.9-991111-01 and 2.9-991111a don't.
- With it all 458 functions match. With Sony's 2.9-991111a 454 do, and no other release that was tried reaches more. The other four differ there in any form that was tried: the stack frame of VEH_init_prim has 176 bytes in place of 144, and in CAR_Calculate_Roof_Forces, CAR_Calculate_Car_Forces_And_Position_Wheels and
  CAR_Generate_Collisions_Forces_Between_Two_Cars addresses that are kept on the stack have each other's slots.

`tools/cc.sh` calls SN's `cc1.exe` and `as.exe` directly. The preprocessor is that of Sony's 2.9-991111a, because SN's driver doesn't find its own without help. It makes no difference: with SN's or that of Sony's 2.9-991111 all 458 match as well.

Unoptimised files show in the prologue: `move $fp,$sp` in all 105 functions of 16 files, and in none of the other 27; they are the same files as in the American release. How many functions of the finished source match with other compilers and options:

| | Match |
|---|---|
| **SN's 2.9-991111b, compiler and assembler** | **458** |
| compiler SN's 2.9-991111b, assembler 2.9-991111a | 458 |
| compiler SN's 2.9-991111b, assembler 2.9-991111 | 316 |
| compiler and assembler 2.9-991111a | 454 |
| compiler 2.9-991111, assembler 2.9-991111a | 454 |
| compiler 2.9-991111-01, assembler 2.9-991111a | 387 |
| compiler 2.9-990721, assembler 2.9-991111a | 245 |
| `-O1` in place of `-O2` | 127 |
| `-O3` in place of `-O2` | 409 |
| the optimised files with `-G8` | 234 |
| `-fno-strict-aliasing` | 370 |

No setting gains a function that the chosen one misses. SN's package has a second assembler, Ps2EeAs.exe, which can't read the output of ten files.

- **Certain:** the compiler and the assembler; `-O0` and `-O2` for the files named in README.md; `-G8` for the unoptimised files.
- **Almost certain:** `-G0` for the 27 optimised files. None of them has a `$gp`-relative address, and none of their variables lies in .sdata or .sbss.
- **Unknown:** the setting for front2.c, which has no code.

`docs/idioms.md`, first and last section, says which C gives which instructions.

## Mistakes of the original

They are kept, and 58 places are marked: `grep -rnw "BUG:" src`. Three that matter most:

- **NuGScnRead gets an end of the buffer that lies far behind the buffer** in several places, such as the 13,478,216 bytes of the missions' buffer for the menus' 7,107,200 (load.c), so a scene that is too large would be written over other data.
- **INGAME_InGame** (ingame.c): a loop that starts 50 effects uses the counter of the loop over the cars around it. So the cars 1 to 50 are left out in that frame, and car 50 gets the pause before the next damage that is meant for the player's car.
- **SNDMAN_Update** (SND_MAN.c): `(int) SND_Rand() * 60` turns the random number into 0 before the multiplication, twice.

Some are mistakes in this release only. They are left from the American one, whose picture and frame rate are others:

- OVERLAYS_DrawClock: the hundredths still count 60 frames to a second, so they don't fit the seconds.
- MULTI_Running: the clock for two players still counts 60 frames to a second, so its second lasts 1.2 real ones. The icon in the game with the bus stands at line 180, where the others are at 200.
- HAZE_GetScreenCoord: the middle of the picture is at line 224 of 448, so the haze lies 16 lines of a field too high. LENS_MakeSun2D, which works the same way, was changed.
- CAMERA_TakePhotos: the shutter leaves the lowest 16 lines open while it is shut.

Some other counts of frames are still the American ones, so these times last 1.2 times as long: 600 frames for the flight of a rocket, 300 for adrenaline, 120 for the pictures of the first menu, and others. They have no note, because nothing says whether that was meant.

## Not checked

- Nothing was run. What the game does on screen comes from reading the code.
- The prototypes in `library.h` were written from knowledge of the libraries, and nu2's from the calls. A match confirms the number of parameters and their kind, not more.
- The names of the pad's buttons in `library.h` are Sony's, written from memory. The bits themselves agree with the recorded members that the code sets for them, with the pictures of the buttons, and with the texts beside those.
- Ten places in the source are marked `guess:`, in driver.c, enviro.c, ingame.c, pedest.c, savegame.c, script.c and yakuza.c.
- `match -l` lists 1,365 notes on structure in 116 functions: the recorded lines suggest another form of the source there. Most are about braces and blocks, such as `else { if` for `else if`, or an early `return`. The bytes don't decide between the forms.
- The disc's other files weren't looked at: whether the texts have American words, which films there are, what the scripts do with command 226.
