# Ultimate Mai Shiranui

## Introduction

**Ultimate Mai Shiranui** is a M.U.G.E.N character edit of Mai Shiranui, the iconic kunoichi from SNK's Fatal Fury and The King of Fighters series.

### Character Background

Mai Shiranui is a ninja of the Shiranui clan who specializes in fire-based ninjutsu and fighting with steel fans. She first appeared in *Fatal Fury 2* (1992) and has been a recurring character in the Fatal Fury and King of Fighters franchises. She is known for her cheerful personality, acrobatic fighting style, and her long-standing (often one-sided) romantic interest in Andy Bogard. Her signature techniques include the Chou Hissatsu Shinobi Bachi (fan attacks), Kagerou no Mai (fire dance), and Musasabi no Mai (diving kick).

### Original Creator

- **Author:** ELECTR0
- **Version Date:** September 11, 2024
- **M.U.G.E.N Version:** 1.0

### Credits

- **Cyberbot FX sprites:** Kong
- **MVC2 sprite FX:** Kong
- **Mai sprites:** sekirei (Mai by sekirei)

All works by ELECTR0 are open source. Feel free to use this character however you want.

---

## System Architecture

### Fight Mode Overview

The character uses a standard M.U.G.E.N 1.0 state machine with:

- **Life:** 1000
- **Power:** 3000
- **Attack/Defence:** 100
- **Air Juggle:** 15 points
- **Physics:** Standard stand (S), crouch (C), and air (A) state types
- **AI:** Full AI support via Var(59) with 63 CPU command triggers (CPU1–CPU63)

### State Architecture

#### Common States (from `common1.cns`)

| State | Type | Description |
|-------|------|-------------|
| 0 | S | Stand |
| 10–12 | S/C | Crouch transition |
| 11, 13 | C | Crouching |
| 20–21 | S | Walk forward/backward |
| 40, 45, 50–52 | S/A | Jump start, air jump, jump up, jump land |
| 100 | S | Run forward |
| 105 | S | Hop backward (back flip) |
| 120–155 | U | Guard (stand, crouch, air) |
| 170–175 | S | Lose / Draw |
| 5000–5210 | S/C/A | Get-hit states |
| 5070–5110 | A/L | Tripped, downed, lying |
| 5120, 5150 | L | Get up, defeated |
| 5200–5210 | A | Air recovery |
| 5500 | S | Continue screen |
| 5900 | S | Initialize |

#### Normals (Standing)

| State | Anim | Description |
|-------|------|-------------|
| 200 | Stand Light Punch (x) | Close range |
| 205 | Close Light Punch | Point blank |
| 210 | Stand Medium Punch (y) | Mid range |
| 215 | Close Medium Punch | Point blank |
| 220 | Stand Strong Punch (z) | Far range |
| 225 | Close Strong Punch | Point blank |
| 230 | Stand Light Kick (a) | |
| 240 | Stand Medium Kick (b) | |
| 250 | Stand Strong Kick (c) | |
| 270 | Close Medium Kick | |
| 280–281 | Close Strong Kick | |

#### Normals (Crouching)

| State | Description |
|-------|-------------|
| 400–420 | Crouch Light/Medium/Strong Punch |
| 430–450 | Crouch Light/Medium/Strong Kick |

#### Normals (Jumping)

| State | Description |
|-------|-------------|
| 600–620 | Jump Light/Medium/Strong Punch |
| 630–650 | Jump Light/Medium/Strong Kick |

#### Special Moves

| State | Command | Description |
|-------|---------|-------------|
| 1000–1002 | qcf + x/y/z | Fan Toss (Light/Medium/Strong) |
| 1100–1101 | qcb + a / qcb + b,c | Fire Burst |
| 1200–1203 | qcf + a/b/c | Fan Twirl |
| 1300–1302 | hcb + x/y/z | Elbow |
| 1400 | d, db, b + x/y/z | Fire Sash |
| 1500–1502 | qcb + x/y/z (air) | Dive |
| 1600–1601 | Wall jump | Wall Jump |

#### Throws

| State | Command | Description |
|-------|---------|-------------|
| 800 | Karate Toss (f+c, b+c) | Leg Toss |
| 810 | FToss (f+z, b+z) | Forward/Back Toss |
| 880 | holdfwd + z (air) | Air Toss |

#### Hyper Moves

| State | Command | Power | Description |
|-------|---------|-------|-------------|
| 3000 | hcb + x+y / y+z / x+z | 1000 | Hyper Elbow |
| 3100 | qcf + x+y / y+z / x+z (air) | 1000 | Hyper Flame Spin |
| 3200 | qcf + a+b / b+c / a+c | 1000 | Hyper Fan Twirl |

#### Other States

| State | Description |
|-------|-------------|
| 7000–7031 | Roll (recovery) |
| 77337733 | Super Jump (D,U) |
| 9000–9051 | Recovery Roll, Move List |
| 9800–9905 | Intro / Pre-intro animations |
| 181–185 | Victory poses (Champion, Relax, Dress, Umbrella) |

### Animation Structure

- **AIR file:** `Ultimate_Mai_Shiranui.air` — Created in Fighter Factory Ultimate
- **SFF:** `Ultimate_Mai_Shiranui.sff` — Sprite data
- **Clsn2:** Collision boxes defined per animation frame
- **Animations:** Stance (0), Turning (5–6), Crouch (10–12), Walk (20–21), Run (100), Hop (107), Guard (120–132), normals, specials, hypers, get-hit, victory

### Command Inputs

- **Directions:** U, D, F, B, DB, DF, UB, UF
- **Buttons:** x (light punch), y (medium punch), z (strong punch), a (light kick), b (medium kick), c (strong kick), s (start)
- **Hold:** holdfwd, holdback, holdup, holddown, holdz, holdc
- **Recovery:** x+y (recovery roll)

### AI System

- **Var(59):** AI active when = 1
- **CPU1–CPU63:** AI activation commands (various input sequences)
- **AI behaviors:** Guard (stand/crouch/air), run, hop back, walk back, crouch, wall jump, throws, normals, specials, hypers
- **Distance-based logic:** Uses `p2bodydist X`, `p2bodydist Y` for spacing
- **Random triggers:** `random` for decision variety

---

## Related Documentation

- [docs/log.md](docs/log.md) — Creator history and version log
- [docs/TRANSLATION.md](docs/TRANSLATION.md) — Translation notes (all source in English)

---

## License

**Creative Circle License**

This character is an edit by ELECTR0 based on the original Mai Shiranui by SNK. All works by ELECTR0 are open source. Use freely with appropriate credit to the original creator and asset contributors (Kong, sekirei).
