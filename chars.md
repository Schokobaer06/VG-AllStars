# Char Moveset

## Input Reference & Controls

### Attack Buttons

- **`x`** – Light Punch
- **`y`** – Medium Punch
- **`z`** – Heavy Punch
- **`a`** – Light Kick
- **`b`** – Medium Kick
- **`c`** – Heavy Kick
- **`s`** – Taunt / Start

### Directional Notations

- **`F`** – Forward (towards opponent)
- **`B`** – Back (away / block)
- **`U`** – Up (jump)
- **`D`** – Down (crouch)
- **`D, DF, F`** – Quarter-circle forward
- **`D, DB, B`** – Quarter-circle back

### Input Mechanics

- **`+` (Simultaneous):** Press multiple buttons at once
(e.g., `x+y`)
- **`/` (Hold):** Hold a button or direction
(e.g., `/z`)
- **`~` (Release / Negative Edge):** Trigger on button release
(e.g., `~z`)
- **`~[Ticks]` (Charge):** Hold direction for X ticks, then tap opposite
(e.g., `~60B, F + x`)
- **`F, F` / `B, B` (Double-Tap):** Forward dash / backdash
- **`D, U` (Super Jump):** Tap down, then immediately up
- **State Conditions:** Grounded (`S`), Crouching (`C`), or Airborne (`A`)

## Global Mechanics

### `Domain Expansion`

- **Activation & Startup:**
  - Requires an opponent within range;
  - Features a brief startup animation without `Armor`;
  - Getting hit before the domain opens cancels the move without triggering `Burnout`;
  - Opponent opening their own domain during startup will activate a `Clash`;

- **Empty Activation:**
  - If no opponent is within range, a small `Black Dome` appears around the user
    for a few seconds and immediately triggers `Burnout`;

- **Fullscreen Takeover:**
  - Once opened, the domain replaces the entire stage background;
  - Traps all active fighters inside;
  - Applies aktive/passive `Buffs` / `Debuffs`;
  - Unlocks domain-specific moves until the `Timer` expires;
  - When the `Timer` hits `0`, it triggers `Burnout`, which automatically forces
    the domain to close;

- **Counterplay:**
  1. **`Domain Clash`:**
     - Opening a domain during the opponent's startup or while trapped inside
       triggers a `Domain Clash`
  2. **`Anti-Domain` Moves:**
     - Character-specific defensive counters that grant temporary immunity to
       domain effects (e.g., Terrarian's *Ankh Shield*);
  3. **`Domain Bypass`:**
     - Utility moves that temporarily ignore or freeze domain rules
       (e.g., Creative Steve's `/tick freeze`);

- **`Burnout` (Cooldown State):**
  - Triggered when the domain `Timer` reaches `0`, when an activation whiffs
    (`Empty Activation`), or when losing a `Clash`;
  - Automatically closes any active domain owned by the user;
  - Reduces `Meter` gain and inflicts `Self-Damage` if the player forces another
    `Domain Expansion` while `Burnout` is active;

  - **`Domain Clash` (Tug-of-War State):**
  - Triggered when an opponent initiates their own `Domain Expansion` during the
    user's startup animation or while already trapped inside an active domain;
  - Spawns a `Button-Mash Bar` in the center of the screen where both players mash
    a designated button to push the marker toward the opponent's side;
  - If triggered during startup, the marker starts dead center; if triggered late
    inside an already active enemy domain, the marker starts disadvantaged on the
    challenger's side;
  - While the `Clash` is active, all passive `Buffs` / `Debuffs` from both domains
    cancel each other out, and both `Timers` drain faster simultaneously
    (leaving the winner with reduced remaining domain time);
  - Pushing the marker onto the opponent's side accelerates their `Timer` drain
    even further;
  - The first player whose `Timer` reaches `0` (or whose end of the bar is overwhelmed)
    loses the `Clash` and is immediately inflicted with `Burnout`, shattering their
    domain and leaving the winner in full control;

### `Rush Clash` (`Barrage Clash`)

- When two rapid-strike moves collide simultaneously, both fighters lock into a
  close-up button-mash clash using the same `Tug-of-War Bar`; the winner deals
  heavy knockback and bonus damage.

## Steve

### Other

- **States:**

  - [`Base Steve`](#steve)
  
  - [`Creative Mode Steve`](#creative-steve)

- **Intro:**

Nether portal spawns and steve walks through;
he will acknowledge the opponent;
and then he will hit [this pose](https://i.redd.it/c497tsof6stc1.jpeg)

### Normals

- **Iron Barrage:**

An Iron Golem will come out like a stand and hit the opponent with `2 punches`;
then it will `kick` the opponent a bit in the `air`;
then it will `kick` him to the `ground`;
then it will `kick` him away;

- **Diamond Sword Strike:**

Steve will pull out a Diamond Sword and `strikes` the opponent `2 times`;
then he will do a `barrage` of strikes;
then he will `kick` him in the `air`;
then he will `shot` a bunch `arrows` into him;
then he will `teleport` up and `slamms` him down with a mace

### Specials

- **Spear Strike:**

> Air attack

Steve will `fly` forward with elytra and diamond spear equipped on high speed;
If he `strikes` the the opponent he will continue flying forward and `impale`
the opponent on the wall;

- **Potion Punch:**

Steve will drink a `strenth & Speed Potion` and tries to hit
the opponent with `a punch`;
if it connects he will throw `2 punches`, move behind him and hit him with `1 punch`,
`teleport` again before him and hit `1 punch`; `repeat` previous attack `2 times`;
then we will `launch` the opponent forward;
then he will `teleport` behind the opponent, `catch` him and hits him into the ground;
opponent will bounce and then he will be `kicked` by leg and `launched`into the
opposite wall

- **[Iron Rush](#rush-clash-barrage-clash):**

An Iron Golem will come out like a stand and hit the opponent with a
`rush attack`;
then he will be `launched` into the wall

- **Teleport**

`Teleports` forward / backward by throwing an `ender pearl`

### Defensive

- **Wind Chrage Counter:**

Upon getting hit during the `taunt`, steve will hit the opponent with a `wind charge`,
causing a small explosion and
`throwing` them into the wall

- **Guarding:**

Pulls out a `shield` and `sneaks`

- **Revive:**

When dying has a `50%` chance to use a `Totem of Undying` and revive & regenerate;
Only works one time

- **Heal:**

Pulls out Health Potion and eats it;

- **Domain Counter:**

?

### Ultimates

- **[Domain Expansion](#domain-expansion):**

> *Domain Expansion: The Farlands*

`Effect`: ?  

- **/gamemode creative**

Pulls out a [`command block`](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRMPIK_nkCjttIpPlWPg_7y6pnMf1gRECVBNNXoPs8bIW7vPp9l98CB6KU&s=10),
holds it in the air and sets gamemode to [`creative`](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ47KHdh3757_RPzrvf7SpBSrp7kmi-KJmGFDUfjym2Yjx-uH7CHjMMebQ&s=10);
changes state to [`creative steve`](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRo5bLUqvA69T4LaHds25XRVRM5M740rDerqEoBfQW4aV9WIF4qD6Osq5-o&s=10);

## The Terrarian

### Specials

- **Armor Switch:**
Change wearing armor and moves/specials

## Creative Steve

### Details

I dunno if this character should be herobrine or not
