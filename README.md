# Super Mario Engine — 16-Bit x86 Real-Mode DOS Platformer

A complete side-scrolling platformer written from scratch in **16-bit x86 NASM Assembly** (`ORG 100h` `.COM` executable) for the **EL2003 — Computer Organization and Assembly Language (COAL)** semester project.

The game runs in real-mode DOS (`80286+` instruction set) without any external libraries or C runtime—implementing its own VGA Mode 13h graphics driver, custom 20-color DAC palette, flicker-free 64 KB off-screen framebuffer, hardware keyboard and timer interrupt service routines (`INT 09h` & `INT 08h`), `8.8` fixed-point physics engine, enemy AI, interactive blocks, and multi-screen finite state machine.

---

## Table of Contents
1. [Team Members & Work Division](#team-members--work-division)
2. [System Architecture & Frame Pipeline](#system-architecture--frame-pipeline)
3. [Technical Implementation Details](#technical-implementation-details)
4. [Complete File-by-File Reference](#complete-file-by-file-reference)
5. [Gameplay Mechanics, Controls & Scoring](#gameplay-mechanics-controls--scoring)
6. [Compilation & Execution Instructions](#compilation--execution-instructions)
7. [Troubleshooting](#troubleshooting)

---

## Team Members & Work Division

The codebase is modularized into **17 assembly files** divided into two core engineering parts:

### Part 1: Core Engine, Graphics, Hardware Interrupts & World Map — **Muhammad Dawood**
Responsible for low-level DOS memory allocation, VGA Mode 13h video/palette programming, `XLAT`-based sprite blitting, custom hardware ISRs (`INT 08h` and `INT 09h`), tilemap storage, and camera scrolling:
* `mario.asm` — Program entry point (`ORG 100h`), startup initialization, and main state loop
* `const.inc` — Screen geometry, tile IDs, scan codes, `8.8` physics constants, and struct offsets
* `data.inc` — Global state variables, jump tables, initial enemy spawns, working map buffer, and strings
* `video.inc` — VGA Mode 13h setup, DAC palette loader, ROM `8x8` font text renderer, and primitive shapes
* `fbuf.inc` — DOS `64 KB` off-screen framebuffer allocation (`INT 21h`), `ClearFrame`, and `FlipScreen`
* `sprite.inc` — `BuildArtTables` (`XLAT` converter) and 4-edge clipped, mirror-capable `DrawSprite` blitter
* `art.inc` — 20-color VGA DAC RGB palette and pixel-art character matrices for sprites and tiles
* `input.inc` — Custom `INT 09h` keyboard ISR, `INT 08h` `30 Hz` PIT timer ISR, `WaitForTick`, and `Cleanup`
* `map.inc` — Tile coordinate lookup (`GetTile`), solidity checks (`SolidAt`), `SetTile`, `ResetMap`, and `DrawMap`
* `level.inc` — `60 × 12` tilemap array (`map_orig`) defining World 1-1
* `camera.inc` — One-way horizontal camera scrolling (`UpdateCamera`) and left-edge clamping

### Part 2: Gameplay Physics, Entities, HUD & State Machine — **Sheeza Nasir**
Responsible for player kinematics, axis-separated collision detection, enemy AI, interactive blocks, 32-bit scoring, HUD rendering, and screen state transitions:
* `player.inc` — `8.8` fixed-point movement, variable jump height, tile collisions, power-ups, and death/flagpole checks
* `enemies.inc` — Entity pool management, Goomba/Koopa AI, kickable/sliding shells, stomp combo chains, and mushrooms
* `blocks.inc` — `?` block rewards, brick breaking, coin collection, timer countdown, and 32-bit score arithmetic
* `hud.inc` — Top status bar (`SCORE`, `COINS`, `WORLD`, `TIME`, `LIVES`, and heart-based `HEALTH`)
* `render.inc` — World compositor (parallax clouds, castle, entities, animated Mario sprites, and HUD)
* `states.inc` — Finite state machine (`TITLE`, `PLAYING`, `PAUSED`, `DYING`, `LIFELOST`, `WIN`, `COMPLETE`, `GAMEOVER`)

---

## System Architecture & Frame Pipeline

1. **Startup (`mario.asm`):**
   * Sets stack pointer `SP = 0FFFEh` and clears Direction Flag (`CLD`).
   * Shrinks the `.COM` memory block to `64 KB` (`INT 21h AH=4Ah`) and allocates a second `64,000`-byte segment for the off-screen framebuffer (`INT 21h AH=48h`).
   * Converts ASCII pixel-art matrices into palette indices in place (`BuildArtTables`), switches to VGA Mode 13h (`InitVideo`), and hooks `INT 09h` and `INT 08h`.
2. **30 FPS Game Loop (`MainLoop` -> `StPlaying`):**
   * **Step 1 — Frame Sync (`WaitForTick`):** Halts CPU (`HLT`) until the `30 Hz` timer ISR increments `ticks`.
   * **Step 2 — Player Physics (`UpdateMario`):** Applies horizontal acceleration/braking/friction, variable jump velocity, gravity, and axis-separated X/Y tile collision.
   * **Step 3 — Entity AI (`UpdateEntities`):** Activates entities entering viewport range and updates enemy patrol, shell sliding, gravity, and wall/ledge turns.
   * **Step 4 — Entity Collisions (`ResolveEntities`):** Tests AABB overlap (`RectOverlap`) between Mario and active enemies, shells, or mushrooms.
   * **Step 5 — Coin Pickups (`CollectCoins`):** Checks 6 perimeter points of Mario's hitbox against non-solid coin tiles.
   * **Step 6 — Clock & Invulnerability (`UpdateClock`):** Decrements the level countdown once every `30` ticks (`1` second) and ticks down post-damage invulnerability frames.
   * **Step 7 — Pit, Timeout & Flagpole (`CheckDeathAndFlag`):** Triggers pit/timeout death or snaps Mario to the flagpole to start the victory sequence.
   * **Step 8 — Camera (`UpdateCamera`):** Advances `cam_x` once Mario passes screen `x = 160` (clamped to `CAM_MAX = 640`).
   * **Step 9 & 10 — Render & Flip (`RenderWorld`):** Clears framebuffer to sky blue -> draws `0.5x` parallax clouds -> draws visible map tiles -> draws end-level castle -> draws entities -> draws Mario -> draws top HUD -> masks bottom 8 rows -> copies `64,000` bytes to `0A000h` (`FlipScreen`).
3. **Graceful Exit (`Cleanup`):**
   * Reprograms PIT Channel 0 back to `18.2 Hz` (divisor `0`), restores original `INT 08h` and `INT 09h` vectors, switches back to `80×25` color text mode (`INT 10h AX=0003h`), and terminates cleanly via `INT 21h AX=4C00h`.

---

## Technical Implementation Details

### 1. VGA Mode 13h & Custom Palette (`video.inc`, `art.inc`)
* **Resolution & Layout:** `320 × 200` linear framebuffer at segment `0A000h` (`1` byte per pixel, offset `y * 320 + x` computed via `(y << 8) + (y << 6) + x`). The top `16` rows (`row 0`) render the HUD, rows `16–191` (`11` tile rows × `16 px`) render the playable world, and rows `192–199` remain black.
* **Custom DAC Palette:** Indices `0–15` keep the standard BIOS VGA colors for crisp UI text and borders. Indices `16–35` (`PAL_FIRST = 16`, `PAL_COUNT = 20`) are loaded directly into VGA DAC ports `3C8h`/`3C9h` (`6-bit` RGB `0..63`) for authentic sky, brick, pipe, skin, and foliage tones.
* **ROM Font Rendering:** Queries the BIOS `8×8` character bitmap table (`INT 10h AX=1130h, BH=03h`) and draws arbitrarily scaled glyphs (`1×`, `2×`, `3×`) with horizontal auto-centering (`DrawTextC`).

### 2. Flicker-Free Double Buffering (`fbuf.inc`)
* Drawing directly to `0A000h` causes visible tearing and flicker. Instead, all drawing routines write to a dynamically allocated `64,000`-byte segment (`[fb_seg]`).
* `ClearFrame` fills the off-screen buffer with two sky pixels per word (`AX = C_SKY * 257`) using `REP STOSW` (`32,000` iterations).
* `FlipScreen` blits the completed off-screen frame to `0A000h` in a single `REP MOVSW` burst (`32,000` words).

### 3. Hardware Interrupt Service Routines (`input.inc`)
* **Keyboard (`INT 09h`):**
  * Reads scan codes directly from I/O port `60h`, filters `E0h`/`E1h` extended key prefixes and NumLock synthetic shifts (`2Ah`/`36h`), and sends non-specific EOI (`OUT 20h, 20h`).
  * Maintains two `128`-byte arrays: `keys[]` (`1` while held, enabling simultaneous running + jumping) and `keys_hit[]` (`1` only on initial key-down transition, preventing auto-repeat jump/menu spam).
* **Programmable Interval Timer (`INT 08h`):**
  * Programs PIT Channel 0 (`OUT 43h, 36h`) with divisor `39773` (`1,193,182 Hz / 39,773 ≈ 30.0 Hz`).
  * Adds `39773` to a 16-bit phase accumulator (`tick_acc`) each tick; whenever it overflows (`CF = 1`, occurring `18.2` times/second), it chains via `JMP FAR [cs:old_int8]` so the DOS system clock stays accurate, and otherwise acknowledges the PIC directly.

### 4. `8.8` Fixed-Point Physics & AABB Collision (`player.inc`, `map.inc`)
* Horizontal and vertical velocities (`m_vx`, `m_vy`) use signed `8.8` fixed-point representation (high byte = whole pixels/frame, low byte = `1/256` sub-pixel fraction), accumulated into `m_xf` and `m_yf` with `ADC` carry propagation into `m_x` and `m_y`.
* Mario's hitbox is `12 px` wide (`m_x + 2` to `m_x + 13`) and `16 px` (Small) or `32 px` (Super) tall, anchored at his feet (`m_y`).
* Tile lookups convert pixel coordinates `(px, py)` to map indices via `(row << 6) - (row << 2) + col` (`row * 60 + col`), avoiding slow `MUL` instructions.

---

## Complete File-by-File Reference

| File | Module | Key Procedures & Data |
| :--- | :--- | :--- |
| `mario.asm` | Program Skeleton | `start`, `MainLoop`, `NoMemory` |
| `const.inc` | Module 1 (Constants) | Screen/world dimensions, tile IDs (`T_*`), scan codes (`SC_*`), physics constants, entity (`E_*`) & state (`ST_*`) enums |
| `data.inc` | Shared Data | Hero/game variables, `state_table`, `chain_table`, `flag_points`, `cloud_table`, `hud_labels`, `enemy_init`, `entities`, `map_work`, UI strings |
| `video.inc` | Module 2 (Video) | `InitVideo`, `PutPixel`, `FillRect`, `DrawChar`, `DrawText`, `DrawTextC`, `FormatNum` |
| `map.inc` | Module 3a (Tilemap) | `GetTile`, `SolidAt`, `SetTile`, `ResetMap`, `DrawTile`, `DrawMap` |
| `level.inc` | Module 3b (Level Data) | `map_orig` (`60 × 12` World 1-1 tile layout) |
| `sprite.inc` | Module 4a (Sprites) | `BuildArtTables`, `DrawSprite` |
| `art.inc` | Module 4b (Art Assets) | `palette`, `chartab_init`, `spr_small_*`, `spr_super_*`, `spr_goomba*`, `spr_koopa`, `spr_shell`, `spr_mush`, `tiles_art` |
| `fbuf.inc` | Module 5 (Framebuffer) | `InitMemory`, `ClearFrame`, `FlipScreen` |
| `camera.inc` | Module 6 (Camera) | `UpdateCamera` |
| `input.inc` | Modules 7–8 (ISRs) | `InstallKeyboard`, `Int09Handler`, `TestHit`, `ClearHits`, `InstallTimer`, `Int08Handler`, `WaitForTick`, `Cleanup` |
| `player.inc` | Modules 9–10 (Player) | `ResetHero`, `MarioSolidV`, `UpdateMario`, `RectOverlap`, `StartDeath`, `HurtMario`, `CheckDeathAndFlag` |
| `enemies.inc` | Module 11 (Entities) | `ResetEnemies`, `SpawnEntity`, `CountActive`, `FindOverlap`, `UpdateEntities`, `UpdateOneEntity`, `KickShell`, `StompScore`, `HitEnemy`, `HitMushroom`, `ResolveEntities` |
| `blocks.inc` | Modules 12–13a (Blocks) | `AddScore`, `AddLife`, `AddCoin`, `BlockHit`, `UpdateClock`, `TryCoin`, `CollectCoins` |
| `hud.inc` | Module 13b (HUD) | `DrawHUD` |
| `render.inc` | World Renderer | `DrawClouds`, `DrawCastle`, `DrawEntities`, `DrawMario`, `RenderWorld` |
| `states.inc` | Modules 14–15 (States) | `ResetLevel`, `NewGame`, `SetState`, `StTitle`, `DrawTitleScreen`, `StPlaying`, `StPaused`, `StDying`, `StLifeLost`, `StWin`, `StComplete`, `DrawBorder14`, `StGameOver` |

---

## Gameplay Mechanics, Controls & Scoring

### Controls
| Key | Action |
| :--- | :--- |
| **Left / Right Arrow** | Walk Left / Right |
| **Left Shift** | Hold to Sprint (`MAX_RUN = 2.5 px/frame` vs. `MAX_WALK = 1.5 px/frame`) |
| **Space** | Jump (hold for full jump height; release early for short hop) |
| **P** | Pause / Resume gameplay |
| **Enter** | Confirm menu selection / Advance from Level Complete or Game Over screen |
| **Esc** | Return to Title Screen (in-game) / Exit to DOS (from Title Screen) |
| **F1** *(Debug)* | Set level timer to `5` seconds (for testing time-out death) |
| **F2** *(Debug)* | Set coin counter to `99` (next coin triggers `100`-coin `1-UP`) |

### Scoring & Power-Up Rules
| Event | Reward / Effect |
| :--- | :--- |
| **Collect Coin** | `+200` points (`100` coins grants `+1` Life and resets coins to `0`) |
| **Hit `?` Coin Block** | `+200` points + spawns coin pop animation |
| **Hit `?` Mushroom Block** | Spawns Super Mushroom |
| **Collect Super Mushroom** | `+1,000` points + transforms Small Mario into Super Mario (`2 HP`, `16×32` sprite) |
| **Break Brick Block** | `+50` points (Super Mario only; Small Mario bounces off) |
| **Stomp Enemy (Combo Chain)** | `100` -> `200` -> `400` -> `500` -> `800` -> `1,000` -> `2,000` -> `4,000` -> `5,000` -> `8,000` -> `1-UP` (11th consecutive stomp before landing) |
| **Kick Koopa Shell** | `+400` points |
| **Sliding Shell Defeats Enemy** | `+500` points per enemy hit |
| **Flagpole Grab** | `100` to `5,000` points depending on grab height |
| **Level Clear Time Bonus** | `Remaining Seconds × 50` points (maximum score clamped at `999,999`) |

---

## Compilation & Execution Instructions

Because `MARIO.COM` is a **16-bit real-mode DOS binary**, use **DOSBox** to run it on 64-bit Windows, Linux, or macOS.

### Prerequisites
* **NASM** (Netwide Assembler — either 16-bit DOS `nasm.exe` inside DOSBox)
* **DOSBox**

### Method: Build & Run Directly Inside DOSBox (Recommended for 16-Bit DOS NASM)

1. Copy the project folder to `C:\MARIO` and ensure `nasm.exe` is available (for example, inside `C:\Assembly`).
2. Open **DOSBox** and mount both directories:
   ```bat
   mount c C:\MARIO
   mount d C:\Assembly
   set PATH=%PATH%;D:\
   c:
   ```
3. Compile `mario.asm` with NASM's multi-pass jump optimizer (`-O2`):
   ```bat
   nasm -O2 -f bin mario.asm -o MARIO.COM
   ```

4. Run the compiled game:
   ```bat
   MARIO.COM
   ```

---

## Troubleshooting

* **`error: short jump is out of range` during assembly:**
  Ensure you pass **`-O2`** (capital letter `O`, not zero `0`) to NASM (`nasm -O2 -f bin mario.asm -o MARIO.COM`). Some conditional branches in `player.inc` and `enemies.inc` exceed `127` bytes and require NASM's multi-pass jump optimization.
* **`fatal: unable to open include file` in DOSBox:**
  DOSBox `0.74-3` enforces `8.3` short filenames for 16-bit DOS tools. Ensure `constants.inc` is named **`const.inc`** (`5` characters) and matches `%include "const.inc"` in `mario.asm`.
* **`This version of nasm.exe is not compatible with the version of Windows you're running`:**
  Your `nasm.exe` is a 16-bit DOS executable. Run it inside **DOSBox** (Method 1) rather than Windows Command Prompt.
* **Game runs slowly in DOSBox:**
  DOSBox defaults to `3,000` CPU cycles. Press **Ctrl + F12** several times (around `10,000–15,000` cycles) for smooth `30 FPS` gameplay.
* **`Not enough memory for the frame buffer` error on launch:**
  Ensure DOSBox has at least `128 KB` of conventional memory available (default in DOSBox is `632 KB`).