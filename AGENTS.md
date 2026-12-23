### 2026-12-23: Stage 99 (testing branch: KH1's Cure heals only the member chosen)
- **Ask** (owner, 2026-12-23): "Cure shouldn't heal the party, only the ally selected."
- **Cause** (Checked (files + decomp)): KH2's member list (Cure's submenu 4, `0x1403F22E0`) leaves the chosen member as Sora's target (`trap_btlobj_target`, object +0xBF8); KH2's Cure heals every party member near it. t75's KH1 Cure struck Sora only.
- **Change**: `spells::cure_code` (base Sora; Drive Forms keep KH2's): the heal (ATKP 708) and KH1's heal effect go to Sora's target when it is one of the party (`trap_sysobj_party` 0..2, `trap_sysobj_is_exist`, `trap_obj_cmp`), else to Sora. Test VM: each member, an enemy, none.
- **Checked (files)**: KH2's Cure script (disassembled) and the cmd rows; **Checked (decomp)**: the menu's target hand-over. **Assumption**: a target record's +0 is its object's handle (as KH2's Cure reads it).

### 2026-12-23: Stage 98 (testing branch: KH1's flinch, launch, stun and flatten on the ability attacks)
- **Ask** (owner, 2026-12-23): "Abilities should get KH1 stun and launch reactions, keep damage that sora takes KH2 numbers. Finish the abilities".
- **Change**: `modifiers::reaction_writes` + `win/modifiers.rs` (abilities = kh1, KH2's bytes back at kh2): the modifiers' base ATKP rows take KH1's kind (btltbl +8): flinch = KH2's 126 (3, 125) on Sliding Dash 968, Vortex 1007, Aerial Sweep 909, Stun Impact 876, Zantetsuken 1582, Counterattack 1581; launch = KH2's 129 (7, 3 / 45) on Hurricane Blast 1131, Blitz 1896, Ripple Drive 911; Gravity Break 854 none (KH1's kind 8). `win/held_hits.rs` (KH2's hit delivery): base Sora's Gravity Break flattens (t86's `squash::flatten`); Stun Impact stuns: stop kind 0x24 (flag 1, `magic_rows::STUN_ID`) for the KH1 twin record's element-10 share x 1800 frames (`modifiers::stun_frames`, `damage::kh1_resist`); any other hit ends a stun (KH1 0x1402B8E10).
- **Checked (files)**: KH1's kinds and elements (btltbl); the patched rows with the player's 00battle.bin (test). **Checked (decomp)**: KH1 0x1402B8E10 / 0x1402BEEE0 / 0x1402B8730 / 0x1402B7DE0; KH2's reaction groups 0x1403CE980, stop flags 0x14040A910. **Assumption**: KH1's stun timer in 60 Hz frames; KH2's launch arc for KH1's (KH1's is per enemy); the stunned enemy holds still (KH1 plays a dizzy loop).

### 2026-12-23: Stage 97 (testing branch: The Keyblade's motion set fits again; KH1's model builds)
- **Ask** (owner, 2026-12-23): "KH2 sora is showing up even with the option set to KH1 sora".
- **Cause** (his t96 log): `assets: could not build: the Keyblade's motion set came out longer than KH2's (279440 > 270224)`: t92's modifier motions in W_EX010.mset with every system on KH1; the error stopped the whole build, KH1's model with it.
- **Change**: `kh1_assets::DEAD_AT_KH1_ABILITIES` / `keyblade_shares`: at abilities = kh1 the Keyblade rows of the KH2 moves nothing plays then (161, 162, 170, 193, 194, 196, 197) share the first ground swing's Keyblade motion (duplicate-marked, as KH2's own shared entries): 262,464 bytes. A Keyblade set that still won't fit is a log note (KH2's own Keyblade motions stay) instead of stopping the build.
- **Checked (files)**: reproduced with the owner's files (279,440) and fixed (262,464). **Assumption**: nothing plays those KH2 rows at abilities = kh1 (their ptya rows test numbers no item sets).

### 2026-11-14: Stage 96 (testing branch: The root's Magic row reads our Magic list (no more ?))
- **Ask** (owner, 2026-11-14): "on saves that are finished the magic submenu is a ?"; "I can't open the magic submenu because it's a ?".
- **Cause** (Checked (decomp)): the root menu shows KH2's Magic (cmd 2) only while the Magic list's first entry is non-zero, else cmd 0x68, "?" (`cmp word [rdi+0xB68], 0` at 0x1403F2E34 in 0x1403F29E0). t79 moved the list into our memory; this test and its twins (0x1403F27C0, 0x1403F3774), KH2's second list builder 0x1403F2910 (writes and count) and 0x1403F3460's hand-over still read KH2's old +0xB68.
- **Change**: `menu_rows::MAGIC_LIST_SITES` +6, `MAGIC_COUNTS` +1: all point at our list (bytes checked against the Steam exe, tests). **Assumption**: why only finished saves showed it.

### 2026-11-14: Stage 95 (testing branch: Aero's crash: the spell record lives to the release)
- **Ask** (owner, 2026-11-14): "Aero crashes the game, also on saves that are finished the magic submenu is a ?".
- **Cause** (t94 log + decomp): KH2's magic-cast trigger (17) hands Sora's spell record (+0xDA0) to `0x1403C6150` at the release frame; KH2 frees a record once its spell's code has finished (`0x1403C55F0`) and never clears +0xDA0. KH1's Aero (and Stop) cast in their trigger-20 thread and ended it before the release frame: the record was read freed (`0x1403C6161`).
- **Change**: `spells::hold_for_release`: Aero's and Stop's cast thread waits for KH2's release (trigger 21) or the end of the cast motion. `win/cast_guard.rs`: `0x1403C6150` (prologue 40 53 48 83 EC 20) runs only for a record in KH2's live list (0x142A23A70). Diagnostic: the Magic list and submenu rows (command ids, messages) logged when they change.
- **Checked (decomp)**: the record, its list and free, the trigger. **Assumption**: the '?' needs the new log line to find (not reproduced here).

### 2026-11-14: Stage 94 (testing branch: KH1's modifiers hit at KH1's frames with KH1's damage)
- **Ask** (owner, 2026-11-14): "Finish this phase".
- **Change**: `swing_triggers::modifier`: in the modifier slots KH2's own attack windows on Sora (bursts, guard windows) and its no-hurt range go; where the Keyblade has no hit in the KH2 slot (Explosion, Finishing Leap, Counterguard) KH1's hit goes on Sora with the slot's own attack and group (Ripple Drive 34-46, Gravity Break 32-38, Counterattack 8-24). `kh1dmg::MODIFIER_ATKP` + `win/damage.rs`: at damage = kh1 and abilities = kh1 the slots' attacks (968, 1007, 909, 1131, 1896, 911, 876, 854, 1582, 1581) take KH1's rows: Sliding Dash, Vortex / Aerial Sweep, Hurricane Blast, Blitz, Ripple Drive (+ max MP x 3), Stun Impact (element 10), Gravity Break and Zantetsuken (% of HP), Counterattack.
- **Checked (files)**: the slots' KH2 windows and attacks (W_EX010 / P_EX100), KH1's rows (btltbl), the built windows. **Assumption**: the KH2 ATKP rows' reactions stand for KH1's (stun, launch) until a trace; range 44 kept.

### 2026-11-14: Stage 93 (testing branch: KH1's combo modifier rows and tests in KH2's own combo picker)
- **Ask** (owner, 2026-11-14): "Finish this phase"; earlier: "the abilities themselves don't seem to be working".
- **Change**: `modifiers::kh1_set`: at abilities = kh1, Sora's ptya set (table 0x142AE57B8, set 1) rewritten in place in KH1's row order with our rows (Aerial Sweep; Stun Impact, Gravity Break, Zantetsuken, Blitz, Ripple Drive before the finishers; Hurricane Blast before the air finishers; Sliding Dash, Vortex before the swings; Counterattack on Counterguard's id 39), each on its pair's motion slot (t92) and our ability number; KH2's bytes back at kh2, off around the combos patch. `win/modifiers.rs`: KH1's row tests for our rows only in KH2's pick 0x140402D20, part test 0x1404029F0, window test 0x1404027F0 and row check 0x140402750 (the 30% finisher slices, Blitz's side enemy, Sliding Dash / Vortex / Aerial Sweep by KH1's target branches, Hurricane Blast's 100).
- **Checked (decomp)**: KH2's picker and its context; KH1's pickers (through KH1-in-ReCom's kh1_core::combo, its cases in our tests). **Checked (files)**: the rewritten set from the player's 00battle.bin. **Checked (exe)**: four prologues. **Assumption**: KH2's aim is KH1's; reach = KH2's jump height; Aerial Sweep's hop is KH2's jump approach's; Counterattack where KH2 takes Counterguard. Still KH2's: the slots' ATKP (next version).

### 2026-11-14: Stage 92 (testing branch: KH1's combo modifier motions in their pairs' motion slots)
- **Ask** (owner, 2026-11-14): "Finish this phase" (Phase 5: KH1's abilities and specials).
- **Change**: `kh1_assets::MODIFIERS`: with abilities = kh1 the asset build writes KH1's Sliding Dash (106), Vortex (109), Aerial Sweep (112), Hurricane Blast (107), Blitz (108), Ripple Drive (113), Stun Impact (114), Gravity Break (115), Zantetsuken (116) and Counterattack (111) into the paired KH2 abilities' motion slots (164, 163, 191, 192, 169, 166, 165, 167, 172, 171), each with KH1's hit, combo and trail windows and the slot's other KH2 triggers moved with the hit (swing_triggers, as the swings). The Config's Abilities row rebuilds.
- **Checked (files)**: the slots (each only row id x 4); KH1's frames and windows (the owner's xa_ex_0010.mset, as KH1-in-ReCom's kh1_core); W_EX010 266,304 and P_EX100 (KH1 model) 2,582,224 under KH2's. **Assumption**: the KH2-skeleton build stays under KH2's size too (not run offline). Nothing picks these motions until the rows (next version).

### 2026-11-14: Stage 91 (testing branch: No KH2 combo modifiers or finishers at abilities = kh1)
- **Ask** (owner, 2026-11-14): "With abilities set to KH1 I don't want to see any KH2 combo modifiers or finishers at all".
- **Change**: `kh1_assets::abilities::HIDDEN`: Slapshot, Horizontal Slash, Aerial Dive, Combo Boost, Air Combo Boost, Finishing Plus, Negative Combo, Berserk Charge. `win/abilities.rs` wraps KH2's ability screen list build `0x140360920` (ids 0 for the call) and the ability block build `0x1404014A0` (equipped bit clear for the call), both putting Sora's entries back after; their AP is 0 in the KH1 item table. The save keeps them; at kh2 everything is back.
- **Checked (decomp)**: both functions walk Sora's record +0x54; the screen keeps entry indices; the item-id effects in `0x140401730`. **Checked (exe)**: prologues 40 53 48 83 EC 20 / 40 57 48 83 EC 40. **Assumption**: these two are KH2's only reads that show or apply Sora's abilities (the AP totals read the row's +7).

### 2026-11-14: Stage 90 (testing branch: KH1's action abilities in their KH2 pairs' slots)
- **Ask** (owner, 2026-11-14): "At this moment just move onto the next phase" (Phase 5); answers: specials KH1's way on Triangle; KH1's abilities at KH2's unlock points; KH2's 80 slots: "(a) KH1 swaps into its pair's slot".
- **Change**: `ability_rows` + `win/abilities.rs`: after KH2's table loader, a copy of KH2's `item` table (`0x142A25370`) whose 14 paired rows carry KH1's action abilities (name, description, KH1's AP, ability number 200 + k); KH2's pointer is the copy at abilities = kh1, KH2's own at kh2 (Config row, at once). The save keeps KH2's ids: KH2 gives each KH1 ability where it gives its pair (boss bonuses); KH2's combo rows test KH2's numbers, so the paired KH2 moves are off. Pairs: Upper Slash/Sonic Blade, Magnet Burst/Strike Raid, Vicinity Break/Ars Arcanum, Aerial Finish/Ragnarok, Slide Dash/Sliding Dash, Dodge Slash/Vortex, Aerial Sweep/Aerial Sweep, Aerial Spiral/Hurricane Blast, Flash Step/Blitz, Explosion/Ripple Drive, Guard Break/Stun Impact, Finishing Leap/Gravity Break, Retaliating Slash/Zantetsuken, Counterguard/Counterattack. Names in `msg/us/sys.bar` (0x5720..0x573B), now written at every launch whatever the settings.
- **Checked (decomp)**: Sora's list (save +0x24F0 +0x54, 80 entries), the add `0x1403A1330` and its callers, the ability block `0x1404014A0` / `0x140401730` (256 bits, item-id switch), `ptya` checks by number (`0x140402750`), AP total `0x140351560`. **Checked (files)**: KH1's AP (btltbl 0x33D8); every pair a Sora action ability from `bons`, no switch case, no Limit gate; KH2's other rows unchanged (test with the player's 03system). **Assumption**: KH2 reads sys.bar once at boot; the ability block updates at the next status build after a switch. No KH1 move yet: each comes in its own version.

### 2026-11-14: Stage 89 (testing branch: Damage = KH1: KH1's formula on Sora's swings and spells)
- **Ask** (owner, 2026-11-14): "Make these all 1:1"; spell damage: "(a) KH1's damage, new toggle"; Sora's Strength = KH2's own; enemies keep KH2's HP; damage taken stays KH2's.
- **Change**: Config row `damage` (10th on the mod page). `kh1dmg`: KH1's damage function `0x1402BFA80` and KH1's rows for base Sora's swings, finishers, Fire, Blizzard, Thunder, Cure, Gravity and Aero's wind. `kh1_assets::kh1_records`: KH1's enemy records read from the player's .mdls AI scripts (KH1-in-ReCom's reader). `win/damage.rs` in KH2's damage function: base Sora's mapped attacks take KH1's number against the enemy's KH1 twin record (Shadow / Soldier / Large Body) or the ordinary stand-in nearest its level; Cure heals KH1's power + max MP.
- **Checked (files)**: Sora's KH1 rows and the curve from the owner's btltbl. **Checked (decomp)**: KH1's damage function; KH2's status, enmp and lvpm fields. **Assumption**: KH2 ids 1000..1002 are Shadow / Soldier / Large Body; KH2's Keyblades take the Kingdom Key's crit; stand-ins by level, not world (to confirm).

### 2026-11-14: Stage 88 (testing branch: KH1's spell sounds in KH2's sound bank)
- **Ask** (owner, 2026-11-14): "Make these all 1:1" (KH1's sounds for the spells).
- **Change**: `kh2_formats::scd_merge` adds sounds of one SEDBSSCF bank to another; the build writes `se/se000.win32.scd` = KH2's system bank + KH1's spell sounds (from KH1's `amusic/se000.dat` HD asset), and each of our spell elements plays its KH1 effect's own program sound (`+0xFC`), by KH2 id 0 x 1000 + its new index. KH2's elements keep KH2's.
- **Checked (files)**: both banks' layouts; the merge keeps every KH2 sound byte for byte and copies each KH1 sound's audio and track (test with the owner's banks); KH1's program sounds per effect (test with the owner's mags). **Checked (decomp)**: KH1 plays a spell's sounds from its effects only; KH2's `SslSeCreate` `0x1401391D0`. **Assumption**: Panacea serves the loose bank at boot; KH2's engine reads KH1's v3 track scripts in its v4 bank.

### 2026-11-14: Stage 87 (testing branch: KH1's Fire re-picks a target)
- **Ask** (owner, 2026-11-14): "Make these all 1:1" (Fire: KH1's re-pick).
- **Change**: `kh1_assets::spells` Fire: a ball cast with no target picks, each frame, KH1's best enemy within 500 of it (score d x (1 + 2(1 - cos)), the first taken, later ones only if smaller) from KH2's target searcher, and homes on it at KH1's 3 degrees; a ball cast at a target keeps KH2's / KH1's dead-target rule (straight on).
- **Checked (files + decomp)**: KH1's pick (KH1-in-ReCom 7.4b, `0x1402B0E90`), the script's `L000fc` / `L0013e`. Test VM. **Assumption**: part centres for KH1's actor positions; a target already gone at the release counts as none.

### 2026-11-14: Stage 86 (testing branch: KH1's Gravity squash and flatten on KH2's enemies)
- **Ask** (owner, 2026-11-14): "Make these all 1:1" (Gravity: KH1's effect under the falling sphere).
- **Change**: KH1 has no slow there: it squashes (KH1-in-ReCom M7 f2, Checked (decomp + files)). `stop` table kinds 0x22 (under the sphere, no flags) and 0x23 (flattened, flag 1). The Gravity script marks every enemy within 170 x the sphere's scale each fall frame (`trap_obj_stop`, one frame). The Gravity hit (t85's deliveries) flattens through KH2's `0x1403B6730` (68 ground / 75 air by `0x1403BA9A0`); a reacting hit knocks it out. `win/squash.rs` wraps KH2's stop tick `0x14040A830`: KH1's height step (`squash.rs`) on the object's scale `+0x34`.
- **Checked (decomp)**: KH2's object scale and world matrix (`0x1403CCB90`), the stop tick and `trap_obj_stop`; KH1's numbers (KH1-in-ReCom, Checked there). Test VM: the marks each fall frame; the height steps frame by frame. **Assumption**: KH2's can't-be-stopped enemies stand for KH1's reaction rules; no KH1 get-up motion in KH2 (ease to 0.95, then +0.05).

### 2026-11-14: Stage 85 (testing branch: KH1's held hits under Stop)
- **Ask** (owner, 2026-11-14): "Make these all 1:1" (Stop: KH1's held hits).
- **Change**: `win/held_hits.rs` + `held_hits.rs`: KH2's six hit deliveries (`call [r9+0xC0]` at `0x1401CACAB`, `0x1403D0879`, `0x1403D1930`, `0x14043295D`, `0x140538B47`, `0x14053AADF`) call ours: a hit on an object held by KH1's Stop (stop kind 0x20) is kept in KH1's queue (first at once, each next 6..11 frames later), not a Stop strike; once that Stop ends the kept hits go through the object's own hit slot with a record from KH2's pool (`0x142A24530`), at KH1's pace. Gone objects drop their hits; downed ones drop them (KH1 `0x1402B7B90`); a push from a gone attack uses its kept centre.
- **Checked (decomp)**: KH1's queue and pop (`0x1402BF630`, `0x1402B8E10`, `0x1402BF160`, `0x14031BA30`); KH2's delivery, pool and live lists. **Checked (exe)**: the six sites. **Assumption**: the first held hit lands the frame after Stop; hit sparks stay at the contact.

### 2026-11-14: Stage 84 (testing branch: Gravity, Stop and Aero learnt at their story points)
- **Ask** (owner, 2026-11-14): "Finish this phase."; the unlock list approved ("also approved").
- **Change**: `magic_rows::UNLOCKS` / `unlock_writes`, `combo_tables::patch_unlocks` (after KH2's table loader, with magic = kh1, put back at kh2): Sora's rows of KH2's victory bonuses (`bons`, `0x142AE58F8`) get the spell item as their second bonus item: Gravity at Phil's Training (57), Oogie Boogie (19), Hades (8); Stop at the Cornerstone of Light (16), Pete in Timeless River (4), Luxord (24); Aero at the Dark Thorn (3), the Storm Rider (10), the Transport to Remembrance (72). A save past those points gets the levels it earned (bonus bits `0x1409ACFB4`), each frame, only upward.
- **Checked (files)**: the reward ids by their KH2 rewards (item names read from the player's sys.bar), every Sora row's second bonus 0. **Checked (decomp)**: the bonus apply `0x1403EDCA0` / its bits. **Assumption**: 72 is the Transport to Remembrance.

### 2026-11-14: Stage 83 (testing branch: KH1's Aero: barrier and wind)
- **Ask** (owner, 2026-11-14): "Finish this phase."
- **Change**: `magic/AERO_1..3.mag` (KH1's xm_air01.mag effects on KH2's THUNDER_n container) with KH1's script: charge; cast at 30 while the motion plays, at once when it changes; the barrier strike on Sora (ATKP 2068, type 9); the lasting look 24 frames later; from Aerora the wind (ATKP 2069, radius 80, struck again every 30 frames) at his body centre while the barrier lasts. `kh2-hook`: KH2's stop table gets kind 0x21 with no flags (a timer KH2 counts down on Sora); the damage wrapper adds it for (18 + max MP bars) x 60 frames on a type-9 hit, leaves the bars in the attack's +0xB0 (read back with trap_attack_get_reflect_count), and halves every later hit on him while it runs (at least 1; heals untouched). MAGC rows for element 8 on Thunder's cast rows.
- **Checked (decomp + exe)**: KH2's stop block and `0x14040A920`, `trap_attack_get_reflect_count` (`0x140432B50`, attack +0xB0), the damage function; KH1's Aero (KH1-in-ReCom 7.10, Checked there; our disassembly). Test VM for the script; tables with the player's files. **Assumption**: the strike's damage is resolved inside trap_attack_strike; KH1's bone 32770 as KH2's body centre. **Not yet**: the wind's KH1 damage; KH1's sounds.

### 2026-11-14: Stage 82 (testing branch: KH1's Stop on KH2's own stop)
- **Ask** (owner, 2026-11-14): "Finish this phase." (Phase 4: KH1's magic; step 4: Gravity, Stop, Aero).
- **Change**: KH2's own stop (object `+0x64C`, `0x14040A920` / `0x14040A830`, skipped think and motion in `0x1403BFD30`) gets KH1's Stop as a kind of its own (`stop` table row 0x20, flag 1). ATKP 2067 (type 8): `win/gravity.rs` stops the struck object through KH2's `0x1403B6730` for (2 + max MP bars) x 60 frames, no damage. `magic/STOP_1..3.mag` (KH1's xm_stop0n effects on KH2's THUNDER_n container) with KH1's script: wait 4, charge, 24-frame cast check, at 28 the strikes: every enemy nearest first in KH1's cylinder (250 / 350 / 500, +-300), KH1's look bound to it until KH2's stop ends, 4 frames apart. MAGC rows for element 7 on Thunder's cast rows. Debug new_spells gives Stop too.
- **Checked (decomp + exe)**: KH2's stop system and its table; KH1's Stop (KH1-in-ReCom 7.9, Checked there; our disassembly of the owner's files: radii 250 / 350 / 500 by the entry's argument). Test VM for the script; tables with the player's files. **Assumption**: part centres for KH1's bodies; flag 1 alone is KH1's stop (no extra KH2 look). **Not yet**: KH1's held hits; KH1's sounds.

### 2026-11-14: Stage 81 (testing branch: KH1's Gravity as a KH2 spell)
- **Ask** (owner, 2026-11-14): "finish step 4"; Drive Forms cast KH1's version ("a for now"); Gravity on every enemy at KH1's full share ("(c) Everyone full").
- **Change**: `kh1_assets::spells` Kind::Gravity (`magic/GRAVITY_1..3.mag` on KH2's BLIZZARD_n.mag container, KH1's xm_gravity0n.mag effects, our script for every sub): marker 240 above the target (else Sora + 200 ahead) for 28 frames; at the release (28) the sphere falls 230 over 60 / 70 / 60 frames growing 0.01 -> 1.0 / 1.5 / 1.6; at the impact one ATKP 2066 strike on every enemy within 170 x S, floor / air impact effect, 20-frame x1.02 fade. `kh2-hook`: ATKP 2066 rows (type 7, KH1 powers 40/55/70), MAGC rows for element 6 (on Blizzard's cast rows: KH1's Gravity cast motions and release), `win/gravity.rs` hooks KH2's damage function `0x1403C12F0` for type 7: current HP x (power + 5 x max MP bars)%, at least 1. Debug `new_spells` ini key gives Gravity.
- **Checked (files + decomp)**: KH1's Gravity from KH1-in-ReCom's notes (Checked there) and our disassembly of the owner's files; KH2's damage function, ATKP and MAGC lookups, trap_effect_set_scale. Test VM for the script; tables with the player's files. **Assumption**: part centres for KH1's bodies; the hand effect on the Keyblade's tip; KH2's invulnerability (general resistance 0) still stops Gravity. **Not yet**: KH1's slow while the sphere touches, KH1's sounds.

### 2026-11-14: Stage 80 (testing branch: Gravity, Stop and Aero in KH2's command and item tables, with names)
- **Ask** (owner, 2026-11-14): "finish step 4" (Gravity / Stop / Aero as KH2 spells; Magic in KH1's order).
- **Change**: `magic_rows` + `win/menu_rows::extend_tables` (run after KH2's table loader `0x1403F4C30`): KH2's `cmd` (`0x142A161E8`) and `item` (`0x142A25370`) tables copied with ours and KH2's pointers set to the copies: commands 797..805 (Gravity, Stop, Aero x 3 levels, on Thunder's rows, elements 6..8), items 84..86 (magic kind, count slots 75..77, on Fire's row). `kh1mp::KH1_SPELL_COSTS`: Gravity 100, Stop 200, Aero 200 (KH1's, already Checked (files)). `kh1_assets::spell_names`: the build (magic = kh1) writes `msg/us/sys.bar` with the 15 names and descriptions at `0x5700`..`0x570E`.
- **Checked (files)**: ids, slots and message ids unused in KH2's tables; KH2's letters; the player's sys.bar reads back with every KH2 message unchanged (tests with `KH2_SYSTEM`, `KH2_SYS_BAR`). **Checked (decomp)**: the tables' lookups (`0x1403B68B0` bsearch, `0x1403E39A0`, `0x1403C4720`). **Assumption**: KH2 cost 18 for the new commands with mp = kh2; English text only. Nothing castable yet: the MAGC rows and spell files come with each spell.

### 2026-11-14: Stage 79 (testing branch: KH2's magic elements 6 to 9, in KH1's order)
- **Ask** (owner, 2026-11-14): "finish step 4": KH2's six magic elements to nine, Gravity / Stop / Aero as KH2 spells, Magic in KH1's order (owner's 2.b).
- **Change**: `menu_rows::magic_patches` (+3 stubs): KH2's element array (`0x142A23A80`, 6 x `0x50`) and its element -> item table (`0x1405C5D18`) move to our memory with room for 9; the 12 RIP-relative and 2 image-relative references, the two end bounds and 11 counts of 6 follow (`0x140025690`, `0x140577600`, `0x1403C5170`, `5440`, `5750`, `5900`, `5940`, `5A90`, `5C50`, `5CE0`, `5DC0`, `0x1403C4840`). The command menu's Magic list (`+0xB68`) moves to ours (room for 9); it and the pause menu's Magic page (`0x14035B440`) take the elements in KH1's order (Fire, Blizzard, Thunder, Cure, Gravity 6, Stop 7, Aero 8, Magnet, Reflect). Items 84 / 85 / 86 for the new elements.
- **Checked (exe)**: every byte. **Checked (decomp)**: every reference to the array, its end and its counts (whole-exe search). **Checked (emulated)**: the Magic list loop and the pause menu's item loop in KH1's order. **Assumption** until tested: KH2's six spells cast, level and show as before.

### 2026-11-14: Stage 78 (testing branch: KH2's command HUD draws up to 16 sprites a menu level)
- **Ask** (owner, 2026-11-14): "Continue with step 3" of `docs/command-menu-rows.md` (the command menu on screen showing up to 12 rows; owner's (a1)).
- **Change**: `menu_rows::hud_patches` and three more stubs. KH2's command HUD (`dk::COMMAND_DRAW`, made by `0x14015E410`, pointer `0x140ABC508`) is allocated `0x8B0` bytes (was `0x670`); its sprite slots move from `+0x20` (9 a level) to `+0x670` (16 a level) and their flags from `+0x140` to `+0x870`. `level x 9` -> `imul r,r,16` at `0x14015AE28`, `AE70`, `B8A8`, `BAC9`, `BB07`, `C3DE`, `D1A3`; flags `disp32` at `0x14015AE37`, `AE81`, `B8BA`, `BADB`, `BB0E`, `C3E5`, `D433`; the slot frees `0x14015AD20`, `AED0`, `AF50` and `CBE0`'s copy; the level step in `0x14015E800`; the clear `0x14015C5D0` rewritten; stubs at `0x14015D1B2`, `D302`, `EA5F`. Rows past 8 need nothing: KH2 places rows, title and frame from the row count (the menu grows upward). Skipped entirely if the HUD already exists when we load.
- **Checked (exe)**: every byte against the Steam exe. **Checked (decomp)**: every slot and flag access (whole-exe search for the slot and flag patterns and the HUD object), the extras per level, the pool of 52. **Checked (emulated)**: the four frees and the clear against KH2's own code. **Assumption** until tested: nothing visible changes (no submenu has more than 8 rows yet).

### 2026-11-14: Stage 77 (testing branch: KH2's command submenus with room for 12 rows)
- **Ask** (owner, 2026-11-14): Magic must list nine spells in KH1's order; owner chose "(a1)": make KH2's own command menu bigger, every submenu with room for 12 rows (step 2 of `docs/command-menu-rows.md`).
- **Change**: `crates/kh2-hook/src/menu_rows.rs` (bytes, tests) and `win/menu_rows.rs` (writes them, always on). The 19 submenus of KH2's `YS::PLAYER_COMMAND` (`0x142A10620`, inline at `+0x28`, `0x80` each, 8 rows) move into slots of `0xC0` in our memory near KH2's code: header at `+0x18`, 12 rows, cursor row / command at header `-0x0C` / `-0x08`. 58 cursor accesses change one displacement byte (`0x74`/`0x78` -> `0xF4`/`0xF8`); 32 `object + disp32` addresses get the slot's displacement; 17 short sites (submenu 0 by `lea r,[obj+0x28]`, the reset loop `0x1403F28C0`, `n << 7` in `0x1403F3AF0`, `0x1403F2470`, `0x1403B1F30`, `0x1403B2800`, and from a submenu's owner in `0x1403B0F20`, `0x1403B1840`, `0x1403B19B0`) jump to stubs that do the same with the slots. Submenus and the submenu stack (`+0xAF0`) are copied over once KH2 built the object (or right after its ctor, through the static init's call `0x140024571`, when we load first). All site bytes are checked first; any mismatch: nothing changed.
- **Checked (exe)**: every site's bytes against the Steam exe (test with `KH2_EXE`). **Checked (decomp + exe)**: the site list, from a may-analysis of the whole exe for registers holding the object or a submenu, each hit read; code nothing calls is left alone. **Checked (emulated)**: each stub run against KH2's original bytes in an emulator for all 19 submenus, and KH2's `0x1403F28C0` run whole on the patched code. **Assumption** until tested in game: menus, Drive, Limits, reaction commands, summons, items behave as before (counts are still at most 8; the HUD still draws 8).

### 2026-11-14: Stage 76 (testing branch: The asset build survives an unreadable archive entry)
The owner (2026-11-14): "sora's animations and model have reverted to KH2 animations for some reason". His t75 log: assets: could not build: negative value in hed entry.

- Cause (Checked (files)): kh1_fifth.hed entry 660 has stored length 0, real length 0xFDFDFDFD; t70's spell step searches KH1's archives past the ones Sora's files sit in, and the hed reader refused the whole archive, so the whole build stopped (no KH1 model or motions).
- kh2_formats::egs: such an entry is passed, the rest of the archive read (tested).
- kh1_assets: each spell built on its own; one that fails is a log note and KH2's own file stays; the rest of the build never depends on it.

### 2026-11-13: Stage 75 (testing branch: Phase 4: KH1's Cure inside KH2's own Cure)
The owner: "perfect finish phase 4 now".

- magic/CURE_1..3.mag built like the other spells: KH2's file and script for the Drive Forms, KH1's Cure for base Sora. From xm_cure01..03.mag (all the same, Checked (files)).
- Cast: KH1's charge effect 0 on the Keyblade; release at 36 (t69).
- Release: KH1 heals the command's member else the caster; KH2's menu picks none, so Sora only: ATKP 708 (kind 6) struck onto Sora's own record with trap_attack_strike (as KH2's Cure calls it). KH2's party-wide heal no longer for base Sora.
- KH1's heal effect (effect 1) held over his feet at the body centre's height (0x4001 for KH1's bone 8: Assumption), following him while it plays.
- Not yet: KH1's heal amount, the member choice (open design question).

### 2026-11-13: Stage 74 (testing branch: Phase 4: KH1's Thunder inside KH2's own Thunder)
The owner: "perfect finish phase 4 now".

- magic/THUNDER_1..3.mag built like Fire's and Blizzard's: KH2's own file and script for the Drive Forms, KH1's Thunder for base Sora. From xm_thunder01..03.mag (all the same, KH1-in-ReCom's disassembler, Checked (files)).
- Cast: KH1's effect 0; KH1's tint (sys 52, scene colour to 0.5 over 20) as a KH2 light: trap_light_create(1) / trap_light_set_color(0x40 x3, 20) / trap_light_fadeout(20) (0x1403F6F80, 0x1404309C0 -> 0x1403F76E0, 0x140430A20 -> 0x1403F76A0, Checked (decomp)); back 40 frames after the release, or at once on a cut cast. Assumption: KH2's light tints like KH1's.
- Release (30): flash (effect 3) at the tip; marker (effect 1) on the floor under the centre (+ 2 m along the camera without a target: trap_camera_at/eye).
- List: every enemy nearest first from the target (else Sora), up to 30, with KH2's target searcher (table 6 at 0x140787E80: init 0x14053FB60, search 0x14053FB80, Checked (decomp)).
- Strikes: each enemy still in the 600 / +-500 cylinder struck straight on with trap_attack_strike (0x1404328E0, Checked (decomp)) on ATKP 250, KH1's bolt (effect 2) there, 8 frames apart. Assumption: the in-area test by the part centre (KH1 tests hurt bodies).
- kh2-hook: ATKP 250 base rows effect_on_hit 3 (no KH2 spark over KH1's bolt).
- Not yet: KH1's damage, hit stop, KH1's sounds.

### 2026-11-13: Stage 73 (testing branch: Phase 4: KH1's Blizzard inside KH2's own Blizzard)
The owner: "perfect finish phase 4 now".

- magic/BLIZZARD_1..3.mag built like Fire's (t70): KH2's own file and script for the Drive Forms (sub >= 10), KH1's Blizzard for base Sora.
- From xm_blizzard01..03.mag (KH1-in-ReCom's disassembler, Checked (files)): cast effect 0 on the Keyblade; release at the tip (anchor 0x4003, obj_apply_bone_matrix) with KH1's flash (effect 4) turned by pi; seven shards: six on KH1's cone (0.383, 0, 0.924) turned 60 deg about the facing, starting 19.15 off the axis, then one straight; effects 1 (shards 0, 3, straight) and 5 (the rest); turned by yaw with trap_vector_roty (0x14041CFE0 -> 0x1403B7680, Checked (decomp)).
- One hit per enemy per cast: one attack (ATKP 248) copied per shard with trap_attack_dup (0x1404324D0 -> 0x1404372E0, same owner and group, Checked (decomp)).
- Shard frame in KH1's order: x/z by dir x speed (KH1's unnormalised vector), ray down by 50 + dy with trap_bg_ground_pos (0x14042E8B0 -> 0x1403F3DD0, Checked (decomp)): floor -> 50 above, else own step; place; wait; hit ends; life - 1. Speed 20/30/40, radius 70/90/120, life 26.
- End: KH1 sys1 3 read as loop end (trap_effect_loop_end). Assumption.
- kh2-hook: ATKP 248 base rows take effect_on_hit 3 with Fire's.
- Not yet: KH1's damage, KH1's sounds (KH2 Blizzard's stand in).

### 2026-11-13: Stage 72 (testing branch: Phase 4: KH1's Fire in KH1's order, from the Keyblade's middle)
The owner: "perfect finish phase 4 now".

- Re-read from xm_fire01..03.mag with KH1-in-ReCom's KH1 script disassembler (syscall table from the KH1 Steam exe). Checked (files).
- Ball starts at the Keyblade's middle (KH1: bone 48 at 0.5): KH2 anchor 0x4007 via trap_obj_apply_bone_matrix (table 1 entry 83, 0x14042F6F0 -> 0x1403B50F0 anchor cases). Checked (exe + decomp).
- KH1's release flash (effect 4, sys 74 at the point, turned to Sora's yaw): new element 104, placed by the script.
- Ball frame in KH1's order: life check, homing, fade once life < 20, move 40, place, life - 1, wait, hit ends. First frame 40 along; fade on the 12th frame.
- End: KH1 sys 97 = kill (0x1402BB900 -> 0x1401EC470, Checked (decomp)).
- Shared spell code (cast, release point, shots); Blizzard written, not built yet.
- Not yet: KH1's re-pick within 500 (no native KH2 match found yet), KH1 hit stop.

### 2026-11-13: Stage 71 (testing branch: Phase 4: KH1's Fire attack radius call)
Follow-up to t70 (the owner: "perfect finish phase 4 now").

- `trap_attack_set_radius` takes (attack, radius, height): KH2's trap table 2 at 0x140756B60, entry 11 = 0x1404322F0, flags 3 (Checked (exe)); its body passes args 0..2 to 0x140437C00 (Checked (decomp)). t70's KH1 Fire pushed four values, so the game would have taken the radius as the attack handle. Now three, as KH2's own Blizzard does.
- Test VM: fails any script that leaves values on a value stack between frames (caught this).

### 2026-11-13: Stage 70 (testing branch: Phase 4: KH1's Fire inside KH2's own Fire)
The owner: "perfect finish phase 4 now" (KH1's spells with KH1's effects, KH1's behaviour).

- `magic/FIRE_1..3.mag` built from the player's files: KH2's own spell file with KH1's Fire added (`kh1_assets::spells::fire_mag`). KH2's `fire` BDX code stays word for word (the Drive Forms, sub >= 10, still run it); ours follows, reached through trigger-20/21 stubs that take base Sora's casts (sub < 10) to KH1's Fire. Writer: `kh2_bdx::asm::Asm::finish_onto`.
- One DPX of KH2's 8 effects and KH1's 10 (renumbered +200) and both DPDs. KH2 finds effects by number (0x1402BC9B0, sister's kh2-effects.md, Checked there); its DPX load relocates every DPD of the list (0x1402BDDE0 -> 0x1402C21E0), Checked (decomp).
- Elements: KH2's 13, then ours (100 cast on weapon tip 0x4003, 101 ball, 103 hit, 105/106 wall/clash) in hit-effect group 3. kh2-hook: ATKP 502 rows of subs 0..5 with a hit effect take effect_on_hit 3 at KH2's table load (0x1403F4C30), live with the Config menu's Magic row, restored on KH2. Checked (files): 00battle.bin's ATKP 502 rows.
- HD textures: KH2's own, then KH1's, as remastered/magic/FIRE_n.mag/-i.dds. Assumption: without KH1's HD none are written and Panacea gives SD.
- Checked (files + test VM): base Sora's cast in the merged file flies as our script alone (40 a frame, 30 frames, <= 3 deg a frame homing, fades the last 20); no float push of ours at KH2's 60 fps rewrite positions. Not checked in game. Not yet: KH1's re-pick within 500, KH1's damage, KH1's sounds (KH2 stand-ins 116 / 118).

### 2026-11-13: Stage 69 (testing branch: Phase 4: KH1's casts on KH2's cast rows)
- **KH1's cast motions and release frames on KH2's cast rows (magic = kh1).** The owner (2026-11-13): "finish phase 4"; step 5's first part.
  - `kh1_assets::CASTS`: KH1 54 + 57 / 79 + 82 (Fire), 55 / 80 (Blizzard), 56 / 81 (Thunder and Cure) on KH2's rows 224 / 232 / 236 / 244 / 248 / 256; KH2's magic-cast events (frame trigger 17) at KH1's releases (Fire 28, Blizzard 28, Thunder 30, Cure 36; KH1-in-ReCom's decoding of `xm_*.mag`, Checked (files) there); other triggers moved piecewise (`swing_triggers::cast`). Checked (files) for both games' motions and triggers (test `canon_hidden_bones`).
  - `build_into` takes the Magic setting; the Config's Magic row rebuilds. KH2's spells themselves still run. Not checked in game.

### 2026-11-13: Stage 68 (testing branch: the hidden bones agree across KH1 and KH2 motions)
- **Hidden bones agree across KH1's and KH2's motions (both models).** The owner (2026-11-13): "KH1's sora only contorts when transitioning into a KH2 animation"; and KH2's model on KH1's animations without the stretching.
  - Cause (Checked (files), offline): KH1's rig and our transfer turn the bones no vertex hangs on (KH1's root, spine helper, wrist / twist helpers, Keyblade chain) up to 180° apart for the same stance; KH2's blends swung everything under them.
  - `convert::set_canon` / `keep_alike`, `player_model::canon_for_kh1_model` / `canon_for_kh2_model`, `kh2_formats::mdlx::bones_used`: hidden bones the two sources turn > 30° apart in four shared stances take the battle idle's turn in every motion we write (37 of KH1's 293, 27 of KH2's 228); mesh bones and palms exact.
  - Measured blends KH1 → KH2 motion, worst joint off the true halfway pose: idle → glide 55 → 18, run → glide 67 → 25; KH2 model run → glide 112 → 66. P_EX100.mset 2,599,536 (KH2's 2,611,760). Not checked in game.

### 2026-11-13: Stage 67 (testing branch: Phase 4: KH2's MP Haste family as KH1's MP Haste, stacked)
- **MP Haste, Hastera, Hastega as KH1's MP Haste, stacked.** The owner (answer): "They stack".
  - KH1 `0x1402BF330`: hit units × (1 + 150 % with MP Haste), at least 1, at most 250 %. KH2: the three add 0.25 / 0.5 / 0.75 to status `+0x20C` (`0x140401730`, sstm `+0x120..+0x128`), read as 1 / 2 / 3 steps. Checked (decomp + files).
  - `kh1mp::hit_units` (tested): 150 % a step, the cap 150 % higher a step past the first (Assumption on "stack"). One step is KH1's exactly. Not checked in game.

### 2026-11-13: Stage 66 (testing branch: Phase 4: KH1's orbs, MP Rage and KH2's MP gains)
- **KH1's orbs, MP Rage and KH2's gains on KH1's MP.** The owner (2026-11-13): "finish phase 4". Step 3.
  - `win/mp.rs`: a gain's source picks its meaning: our hit hook KH1's units; KH2's prize pick-up `0x1403DCA50` (hooked; table `0x1405C7420` rows 5 / 6) KH1's orbs 2 / 15 units (KH1 `0x1402AC080`); KH2's damage-taken handlers `0x1403D5600` / `0x1403D5E50` (hooked) hold back KH2's MP Rage and give KH1's (HP lost × copies, KH1 `0x14029BBD0`; copies = status `+0x22C` / the rate per copy `*(0x142AE5760) + 0x150`); other gains (items, scripts) are KH2 MP at 10 a bar (`kh1mp::Mp::add_kh2`, tested). Checked (decomp + exe) for both games' numbers and fields.
  - Assumptions: KH1's Ether is KH2's 3 bars. Not done: MP Haste (question). Not checked in game.

### 2026-11-13: Stage 65 (testing branch: the mod's Config switches apply at once)
- **Config switches apply at once.** The owner (2026-11-13): "you should have the mod config settings change in game the moment you select an option".
  - `settings::kh1` / `set_kh1`: each system's switch now; every system's hooks installed at launch (Steam), each running KH2's own code while its system is kh2.
  - `win::switch` from the mod page's step (a value changed): movement re-patches or restores Sora's `prty` row 1 and his copy (`+0x130` / `+0x134`, Checked (decomp) `0x14040A480`) and fall cap `+0x138`; combos / defence / mp patch or restore their table bytes (`combo_tables::Saved`); mp sets Sora's max MP now (KH1's bars × 10, or the record's `+7`); camera resets the FOV goal from `+0xE0`. The ini is written at once.
  - Sora's motion files are built again on a thread; Panacea reads loose files on each load (Checked (OpenKH source)); Assumption: KH2 loads them again on a room change.
  - Sora's model stays a next-launch switch: Panacea caches the model's HD texture list (Checked (OpenKH source)).
  - Not checked in game.

### 2026-11-13: Stage 64 (testing branch: magic rows with no KH2 cost keep it)
- **KH1's spell costs skip KH2's free magic rows.** The t62 log: `(2, 0, 100)`, cmd 2 (exec 2, arg 2) given KH1's Thunder cost though KH2 charges nothing for it. `mp::patch_costs` leaves rows whose KH2 cost is 0. Checked (files: the log); Assumption: cmd 2 is not the cast itself.

### 2026-11-13: Stage 63 (testing branch: KH1's lock camera and FOV on KH2's camera)
- **KH1's lock camera on KH2's mode 2, KH1's FOV, the camera in the trace.** The owner (2026-11-13): "trace done. finish the camera."
  - KH2's lock-on camera `0x140176C70` (prologue 48 89 5C 24 08) on Sora runs KH1's lock camera (`0x1401E2650`, from KH1-in-ReCom's `kh1cam`), the target point and part radius from KH2's `0x1403BE000 (0x140ABE540, out)` (point `out + 0x18`, radius `out + 4`). KH1's lock-on start (60-frame blend), re-lock on a new target (60) and unlock (45) from the first frame in mode 2, a new target record and the first frame back in mode 0. Checked (decomp) for KH2's fields and KH1's numbers; Assumption: the part's radius as KH1's lock radius.
  - KH1's FOV 53° as KH2's 1.00403 rad (`kh1cam::kh2_fov`: KH1 `0x14028CAF0` / `0x14018D410` half-height 229 over focal 256 / tan 26.5°; KH2 `0x14019DDE0` / `0x14019CAD0` half-height 208 over focal 256 / tan(fov / 2)) on `+0x38`, `+0xA4`, `+0xB4`, `+0x28`. Checked (decomp); Assumption: KH2's projection scales 1 in the field.
  - KH2's previous goals `+0x74` / `+0x94` written as KH2's snap `0x140164D70` does (t62 zeroed them as if velocities). Checked (decomp).
  - KH1's flat wall probe (`0x140196300`) as eight flat rays on KH2's segment test. Assumption.
  - Trace: camera mode, eye, look and FOV from `0x140718C60`. Checked (decomp) for the fields.

### 2026-11-13: Stage 62 (testing branch: KH1's follow camera on KH2's mode 0)
The owner: "continue with the camera"; "feel free to look at any of the code we did for putting KH1 into ReCoM".

- `kh1cam.rs`: KH1's follow / lock camera, engine-agnostic, copied from the owner's KH1-in-ReCom (testing: `crates/kh1-recom/src/camera.rs` `pub mod kh1`, `kh1-core/src/math.rs`; numbers from the KH1 Steam decomp there).
- `win/camera.rs` (camera = kh1): hooks KH2's follow `0x140165110` (prologue checked); on Sora it runs KH1's follow and writes KH2's goals +0x64 / +0x84 and drawn view +0x18 / +0x08 (spring velocities +0x74 / +0x94 zeroed; Checked (decomp) `0x140165700`); KH2's cut flag +0x41 → behind Sora; a return after other modes → KH1's entry. Walls: KH2's segment test `0x140171210`. Inputs from KH2's pad and options.
- Assumptions: stick y sign / Normal; a ray for KH1's sphere. Not yet: lock camera, FOV. Not checked in game. Docs: `docs/camera.md` (t62).

### 2026-11-13: Stage 61 (testing branch: Phase 4: KH1's MP from Sora's hits)
The owner's choice: MP comes back from the hits Sora lands, as KH1.

- `win/mp.rs`: hooks KH2's hit record `0x1403CE740` (prologue checked; Checked (decomp): owner handle at the attack's +0x10, damage +0x28). A damaging hit by base Sora adds KH1's gauge units through the MP change: finishers (ATKP 129/130/133/134) 6, magic-stat attacks 0, else 3 (KH1 attack data +0x2C, Checked (files)).
- `kh1mp.rs`: `KH1_HIT_UNITS` / `KH1_FINISHER_UNITS`.
- Assumption: KH1's level scaling ×1 (KH2's enemies have no KH1 level). Not checked in game. Docs: `docs/mp-magic.md` (t61).

### 2026-11-13: Stage 60 (testing branch: Phase 4: KH1's MP pool on KH2's MP)
The owner: "go ahead" (Phase 4 step 1; choices: KH1's bars, KH1's refill from hits, KH1's level gains + KH2's MP-up rewards).

- `kh1mp.rs` (tested): KH1's bars and gauge (next bar (bars + 1) × 30 units), KH1's check / payment (units break a bar into bars × 30), 10 KH2 MP a bar (KH2's max MP is the record's byte +7, Checked (decomp) `0x1403C1D90`), max bars = KH1 start + levels 12/24/36/48/60 (Checked (files) btltbl +0x3AC0) + KH2's MP-up rewards (Checked (files) bons: 23, 26, 29, 51, 68).
- `win/mp.rs`: hooks the status build `0x1403C1D90`, the MP change `0x1403D3CF0`, the command state `0x1403D88E0` and a script's MP Charge `0x1403D4A20` (prologues checked); KH1's spell costs into KH2's `cmd` rows (0x142A161E8, cost +0x1C; Fire 30, Blizzard 30, Thunder 100, Cure 100, Checked (files) KH1 attack data +0x30) after the table loader. No MP Charge for base Sora; the gauge kept in status +0x1BC.
- Assumptions: KH1 starts at 2 bars; rewards in order. Not yet: refill from hits (step 2). Not checked in game. Docs: `docs/mp-magic.md` (t60).

### 2026-11-13: Stage 59 (testing branch: Phase 3: KH1's air knock-back path)
The owner (answer): "KH1's exact path" for big hits in the air.

- `win/reactions.rs`: hooks KH2's blow step `0x140422780` (prologue checked; Checked (decomp): sideways × 0.8 floored, rising × 0.8, + 20/49 capped, out = velocity × dt). The launch our reaction hook starts for a big air hit gets KH1's sideways 16 (along KH2's direction) and is moved on KH1's arc of height 20 (`kh1::arc_height`, KH1's gravity, drop capped at 20 a frame) with KH1's drag 0.95 a 30 Hz frame (KH1 `0x14029CC40` / `0x1402B7F20`, Checked (decomp)); velocity written back for KH2's own reads. Other blows untouched (told apart by velocity).
- `kh1.rs`: `KH1_KNOCKBACK_HOP` / `KH1_KNOCKBACK_SPEED`, `arc_height` (tested).
- Assumptions: dt in 60 Hz frames (logged); KH1's drag applies (stick let go). Not checked in game. Docs: `docs/defence.md` (t59).

### 2026-11-13: Stage 58 (testing branch: Phase 3: KH1's air knock-back motions)
The owner: "finish phase 3". KH1's air knock-back (t54's big air hits, defence = kh1).

- KH1 `0x14029CC40` (Checked (decomp)): request 0x50 front / 0x51 (slots 69 / 70, 38 frames), fall queued with an 8-frame blend, launch `0x1402B7F20(actor, 20.0, dir)`, lands on his feet. KH2's launch plays 16 / 18 until landing, then 17 / 19 (`0x1403D2FE0` case 4).
- `kh1_assets::AIR_KNOCKBACK`: rows 66 / 74 ← KH1 69 / 70 + 8-frame blend into the fall + the fall looping (`POSTLUDE`, `Return::Frame`); rows 70 / 78 ← KH1 landing, blended into the battle idle.
- Sizes: `REACH_TOL` 0.12 → 0.16 (P_EX100.mset 2,527,536 of KH2's 2,611,760); W_EX010 rows 70 / 78 share row 22's (same KH1 landing, `SHARED_KEYBLADE`, `map_bar_shared` may now drop a row's own data): 266,960 of 270,224.
- Still KH2's: the launch numbers (question to the owner). Not checked in game. Docs: `docs/defence.md` (t58).

### 2026-11-13: Stage 57 (testing branch: Phase 3: KH1's guard arc)
The owner: "finish phase 3". The guard's arc (defence = kh1).

- KH1's guard meets attacks within 100 degrees either side of his facing (attack data 0x4DA8 +0x64 = cos 100°, the sister notes, Checked (files) there). KH2's guard window ATKP 161 clashes when dot(push, facing) < -cos(+0x22 degrees) (`0x1403D1F40`, Checked (decomp)); 161's range is 120 (Checked (files)).
- `win/combo_tables.rs`: the table-loader hook also runs with defence = kh1 and sets ATKP 161's range to 100 (`install(base, combos, model, defence)`).
- Assumption: only Sora's guard uses 161. Not checked in game. Docs: `docs/defence.md` (t57).

### 2026-11-13: Stage 56 (testing branch: The jump plays once; KH1's top, then its fall)
The owner (t55, trace): "when jumping without high jump equipped, sora does the jump animation a second time mid air". Trace: motion 3 for 27 frames of the rise, then 4 at the top.

- KH2's jump and High Jump rows loop while he rises (returns 12 of 8..21, 21 of 4..36, Checked (files)); ours looped back into KH1's jump. Rows 14 / 806 now hold their last frame (`convert::Return`, `set_return_for`, `kh1_assets::return_at`).
- KH1 plays its top (request 5, slot 9) then its fall (6, slot 10) at the top (`0x1402C7AB0`, Checked (decomp)): the fall row 18 is KH1 9 then 10 (`PRELUDE`), looping on 10 alone; the air flinches' blend (t55) now ends on 9's first pose (0.00, `built_tails_meet`).
- Not 1:1: ledge falls and post-flinch falls show the top first; the High Jump's top (13) isn't played. P_EX100.mset 2,585,600. Not checked in game. Docs: `docs/movement.md` (t56).

### 2026-11-13: Stage 55 (testing branch: KH1's field run back; KH1's blend into the fall and the idle)
The owner (t54): "Now sora is using his KH2 out of battle run, it should be the KH1 out of battle run. When sora gets hit in air ... it doesnt seamlessly transition back into his falling animation. also, when landing, sora doesn't transition from landing to his idle seamlessly".

- `MOVES`: row 10 ← KH1 6 again (t50 undone).
- KH2 switches without a blend where its motions meet end to start (Checked (files), `transition_gaps`: landing → field idle 0.6, air flinch → fall 1.9); KH1 blends 8 frames (`0x14029FA30(.., 8.0)`) and its ends don't meet (15.7 / 16.2). `convert::append_blend` bakes KH1's 8-frame blend onto those ends (`kh1_assets::TAILS`): landing row 22 → KH1 field idle, air flinches 58 / 62 → KH1 fall, and a battle landing row of ours (20 = 5 × 4 + 0, `LANDING_BATTLE`, made on 22; Keyblade row shared) → KH1 battle idle. Each now ends 0.00 from the next start (`built_tails_meet`). P_EX100.mset 2,571,696 (KH2's 2,611,760).
- Assumption: KH2 plays the landing to its end when idle. Not checked in game. Docs: `docs/movement.md` (t55).

### 2026-11-13: Stage 54 (testing branch: Phase 3: KH1's reaction rule, push, knock-down and mercy on Sora)
The owner (2026-11-13, answers): KH1's rule for what reaction a hit gives, KH1's knock-down for big hits, KH1's 30 frames after.

- `win/reactions.rs` (defence = kh1, base Sora): hooks KH2's reaction routine `0x1403D2FE0` (prologue checked). Hit record (Checked (decomp), `0x1403CE740`): +0x26 reaction, +0x28 damage; status +0x5C0 [1] max HP. For KH2 groups 1..4 (`0x1403CE980`): share under 20 % (KH1 `0x1402BF290`) → KH2's flinch and push with KH1's distance (750 × share, at most 150; hook on the hit-back `0x1403CEAB0` for that hit); else on the ground KH2's flinch without push then KH1's knock-down (motion 20 / 21 through `0x1403C86A0` / `0x1403C8310`, front / behind as `0x1403D43B0`); in the air KH2's launch. Then `+0xD70` at least KH1's 30 past the "may be left" (46 / 30 / 58).
- `kh1_assets::KNOCKDOWN`: KH1 slots 65 / 66 (72 frames, in place) into KH2 Sora's free ids 20 / 21 (rows 82 / 86, DUMMs in both sets, Checked (files)), new entries on the front flinch as template (`convert::map_bar_filled`); the Keyblade's rows share row 42's motion (`map_bar_shared`, duplicate-marked), `W_EX010.mset` 268,400.
- Assumptions: motions 20 / 21 act as KH2 damage motions; KH1's 30 counts from "may be left". Not ported: KH1's push curve, KH1's air knock-back. Not checked in game. Docs: `docs/defence.md` (t54).

### 2026-11-13: Stage 53 (testing branch: Phase 3: KH1's flinch motions on KH2's flinches)
The owner: "lets finish phase 3". Fourth system: the hit reaction motions (defence = kh1).

- `kh1_assets::REACTIONS`: KH1 slots 61..64 (ground flinch front / other part / behind / other part, 70 frames, "may be left" 46) and 67 / 68 (air flinch, 30) into KH2's reaction rows 42 / 46 / 50 / 54 / 58 / 62 (motions 10..15, `0x1403D2FE0`; the sister notes §5/§9, Checked (decomp) there; rows Checked (files)); KH2's triggers moved with them (free state 50 → 46).
- `swing_triggers::keyblade_motion`: keychain tolerance 0.03 rad a link (t49 had shipped 0.02, its notes said 0.012), so `W_EX010.mset` with these rows stays under KH2's (268,400 of 270,224).
- KH2 still picks the reaction, the push, the launches and the no-damage time: questions to the owner. Not checked in game. Docs: `docs/defence.md` (t53), `docs/kh1-player-model.md`.

### 2026-11-13: Stage 52 (testing branch: Phase 3: KH1's Square rule (guard standing or walking, roll running))
The owner: "lets finish phase 3". Third system: when Square guards (defence = kh1).

- KH1 (Checked (decomp)): Square handler `0x1402A7B30` guards with Guard equipped when Dodge Roll isn't, or his move speed is under his run speed (stats +8); the ground step `0x1402A5F10` makes the move speed walk 2 up to a 0.8 tilt, run 8 past it. KH2 (Checked (decomp + exe)): `0x1403A81F0` guards only at move speed `+0x1C` 0 (test at `0x1403A83C8`); its speed is the same walk / run pick (`0x1403A8FA0`).
- `win/roll.rs`: the 12-byte test (bytes checked) calls a stub: base Sora guards when `+0x1C` < `+0x12C` (run), others when it is 0.
- Not ported: a tilt of exactly 0.8. Still open: KH1's guard arc. Not checked in game. Docs: `docs/defence.md` (t52).

### 2026-11-13: Stage 51 (testing branch: Phase 3: KH1's Dodge Roll in KH2's roll)
The owner: "lets finish phase 3". Second system: the Dodge Roll (defence = kh1).

- `kh1_assets::ROLL`: KH1 motion 117 (38 frames, 350 forward by 30, "may be left" at 30, Checked (files)) into KH2's roll row 838 (motion 209 = request 0xD1 in `0x1403A81F0`, Checked (decomp); `A180`, rows 836/837/839 DUMMs, Checked (files)), on either skeleton, with its travel.
- `swing_triggers::sora`: a motion without hit windows moves KH2's triggers by its blend-to-idle (range 2, 36) onto KH1's "may be left" (30) (`free_anchor`): Quick Run check 10 → 8, fall check 34 → 28, RC from 7 (test `roll_triggers`).
- `win/roll.rs`: KH2 loads the level's `dodge_roll_star_time` (fmab +0x40, 10/16/24/32) at `0x1403A848D` and stores it as `+0xD70` (60 Hz frames, `0x1403D4CC0` / `0x1403D68B0`, Checked (decomp)); the load now calls a stub that gives base Sora KH1's 12 (KH1 `0x1402C9E60`, the sister notes, Checked (decomp) there). Quick Run and the Drive Forms keep KH2's. Bytes checked.
- Not checked in game. Docs: `docs/defence.md` (t51).

### 2026-11-13: Stage 50 (testing branch: The field run without the Keyblade is KH2's)
The owner (t49): "sora still uses his keyblade out run when he doesnt have a keyblade out".

- `kh1_assets::MOVES`: row 10 (run, field, Keyblade away) no longer takes KH1's 6; it stays KH2's own run (on KH1's body with model = kh1). KH1 has no run without the Keyblade (all three of its run slots hold it, Checked (files); KH1 never puts it away). Rows 8 / 11 stay KH1's 7 / 6; walk and idle unchanged.
- Docs: `docs/movement.md` (t50). Not checked in game.

### 2026-11-13: Stage 49 (testing branch: KH1's palm holds the Keyblade; KH1's field and battle cycles on the right rows)
The owner (t48 video and trace): "Sora uses his KH1 battle idle and KH1 battle run even when he doesn't have his keyblade out. Finishing a combo doesnt seamlessly transition into his idle. The keyblade is still not in his hands".

- **Keyblade.** KH2 hangs a weapon on its object's `sklt` row (objentry +7 → `sklt` at `0x142AE5798`, `0x1403B5C10` / `0x1403EAAE0`, Checked (decomp)); P_EX100's row 1 is KH2's palms 178 / 86 (Checked (files)), other bones on KH1's skeleton. `win/weapon_hold.rs` (model = kh1), after KH2's table loader `0x1403F4C30` (hook shared with combos, `combo_tables::install(base, combos, model)`): a `sklt` row of ours with KH1's palms 101 / 206 (`player_model::PALMS`; 280's parent, Checked (files)) and P_EX100's weapon joint set to it (object tables at `0x142A25030`, rows of 0x60, Checked (decomp)). `W_EX010.mset` in every KH1 slot: KH1's own Keyblade bones 280.. in the palm (`swing_triggers::keyblade_motion`; KH2's Keyblade rig is KH1's 280..291, Checked (files)); blade within 0.11 degrees of KH1's (test `keyblade_on_kh1_hold`), keychain within 0.7 degrees a link, channels at bind left out (`convert::write_motion_tol`), 266,720 of KH2's 270,224 bytes. t48's extra bone removed; the hand map 85 → 202 back. Assumption: the objentry and `sklt` tables are loaded once at boot, before the loader returns.
- **Field / battle rows.** `MOVES`: KH2's .0 is the battle row, .2 the field one, .3 the field with the Keyblade out (Assumption: OpenKH `GetMotionSetIndex`); KH1's idle is slot 0 / 1 in battle, walk and run +1 out of battle / +2 in it (Checked (decomp): `0x1402A01E0`; Checked (files): 4 and 7 crouch, `kh1_cycle_stances`). Now idle 0 ← 1, 2 ← 0; walk 4 ← 4, 6 / 7 ← 3; run 8 ← 7, 10 / 11 ← 6. The finisher ends into row 0, now KH1's battle idle. P_EX100.mset 2,477,792 bytes (KH2's 2,611,760).
- Not checked in game. Docs: `docs/kh1-player-model.md` (t49), `docs/movement.md` (t49).

### 2026-11-13: Stage 48 (testing branch: Keyblade bone on KH1's grip)
Owner: "the keyblade is not in his hands for any keyblade he has equipped" (t44 video, KH1 motions on the KH1 model).

- `player_model::WEAPON_BONE` (293): a bone of ours on KH1's grip bone 280, turned from KH1's grip bind to KH2's hand (85) bind, placed in every motion we write; KH2's hand (85) now maps to it (skeleton data, collision), so the Keyblade hangs from KH1's grip held as KH2 holds it. Assumptions: KH2 hangs the Keyblade from the skeleton data's hand bone; the two binds hold their Keyblades alike.

### 2026-11-13: Stage 47 (testing branch: Looping motions loop)
Owner: "Sora's animations freeze if they play too long. Walking and Running both freeze and so does his idle."

- `convert::write_motion`: the header's return point (`+0x8C`) follows the template's: before the end for a looping motion (idle, walk, run, fall: Checked (files)), the end for a one-shot. It was always the end, so loops froze on their last frame.
- `kh2_round_trip`: reads a KH2 motion from its start (`+0x80` × 2 in key time: KH2's walk keys run 40..112, Checked (files)), not from 0, so KH2 motions moved onto KH1's skeleton keep their whole range.

### 2026-11-13: Stage 46 (testing branch: KH1 High Jump on KH2's High Jump)
Owner: "high jump isnt KH1". The trace (t44) shows KH2 playing motion 201 for the High Jump; its motion is the battle row 806 (201 × 4 + 2; Checked (files): the other rows are DUMMs).

- `MOVES`: row 806 ← KH1 motion 12 (KH1's High Jump).

### 2026-11-13: Stage 45 (testing branch: No root turn on our motions)
Owner: "Guarding still flips sora". KH2's guard motion 173 turns Sora by its root block: rotation y −3.165 with a curve 0 → −2π → 0 (Checked (files)). We kept the block with the curve cut, so the KH1 guard was drawn turned −3.165 (180°).

- `convert::write_motion`: the root block's rotation is zeroed with its translation; the poses carry everything.
- `write_motion_keep_turn`: a KH2 motion moved onto KH1's skeleton (model = kh1) keeps the template's root turn curves, sampled each frame, so KH2's own guard still spins.

### 2026-11-13: Stage 44 (testing branch: KH1 jump on KH2's jump)
Owner: "Sora has his KH1 high jump animation for normal jump, and KH2's High jump for high jump".

- `MOVES`: KH2's jump row (14) gets KH1 motion 8 (KH1's jump; requests 4..7 → slots 8..11) instead of 12, which is KH1's High Jump (requests 9..0xC → 12, 13, 10, 11). KH2's High Jump motion (201) is a DUMM row in `P_EX100.mset` (Checked (files)): KH1's 12 goes there once the set KH2 loads it from is found.

### 2026-11-13: Stage 43 (testing branch: KH1 motions: travel in the bones, one Euler form)
Owner: "Sora still rubber bands during his ground combo", "Sora still flips 180 during his KH1 guard with the KH1 player model".

- Travel: KH2's own motions keep it in the bones (Checked (files): A300 root z 145 / travel 150), KH2 draws the model at the object less the travel; ours took it out, so Sora was drawn behind himself and snapped forward when a swing ended. The trace (t42) showed the object moving by KH1's travel. Now the bones keep it, on both skeletons; converted KH2 motions take it off only for the transfer.
- Euler forms: every motion for KH1's skeleton starts from one reference pose's forms (KH1 battle idle, frame 0), so KH2's blends (which mix Euler numbers) can't go the long way round. Assumption: the cause of the guard's 180° flip.

### 2026-11-13: Stage 42 (testing branch: KH1 idle, walk, run, jump, fall and land motions)
Owner (t41 video): "Sora still has his KH2 walking, running, idle, keyblade idle, jumping, falling etc animation instead of his KH1 animation".

- `kh1_assets::MOVES` (movement = kh1): KH1 motions 0 / 1 (field / battle idle), 2-4 (walks), 5-7 (runs), 12 (jump), 10 (fall), 11 (land) written into KH2's rows for idle 0/2, walk 4/6/7, run 8/10/11, jump 14, fall 18, land 22. KH2's ids from the OG rewrite (rows Checked (files)); the KH1 mapping is an Assumption from lengths, poses and the sister project's request map (docs/movement.md).
- The KH1 slots are now motion set rows (id × 4 + variant), so field / battle variants can differ.

### 2026-11-13: Stage 41 (testing branch: Phase 3: KH1's guard)
Owner: "Finish phase 3". First system: the guard.

- `kh1_assets::GUARD`: KH1 motion 110 (KH1's guard, attack row 0x3D, guard window 10-36, Checked (files)) written into KH2's guard slot 173 with `defence = kh1`; the Keyblade's guard window (range 10, ATKP 161) at KH1's frames, Sora's triggers moved with it, his combo window from KH1's 22.
- The build now takes its KH1 slots by setting (`select_kh1_slots`: swings with combos = kh1, the guard with defence = kh1) and runs when any of combos, defence, model is kh1.
- Not yet: KH1's Square rule (guard on a light tilt too), the guard arc. Plan: docs/defence.md.

### 2026-11-13: Stage 40 (testing branch: Config menu: L1 / R1 to the mod page)
Owner: "make the config menu tab between main config and mod config by using r1 and l1".

- `win/config_menu.rs`: the 9th row (t39) replaced by a page of ours in KH2's own Config screen. L1 / R1 (raw pad word L1 0x400 / R1 0x800, Assumption from the sister project's notes) flips KH2's 8 rows and ours (Movement, Combos, Defence, MP, Magic, Abilities, Camera, a help row, Player Model), each KH2 / KH1, drawn and changed by KH2's own code (`0x140365A20`, `0x140364D70`).
- Leaving the screen on our page writes `kh2-kh1.ini` (applies at the next launch) and gives KH2's values and rows back before KH2's apply `0x140365460` saves them. Hooks: open `0x140365580`, step `0x140364D70`, apply `0x140365460`, text lookup `0x1403AD9A0` (prologues checked).

### 2026-11-13: Stage 39 (testing branch: Config menu: the KH1 in KH2 row)
Owner: "add the config menu", then: a 9th row in KH2's Config that opens our page; settings in `kh2-kh1.ini`.

- `win/config_menu.rs`: KH2's Config row table (`0x1405BC340`, 8 rows of 0x14, Checked (exe)) copied with a 9th row of ours; its 15 `lea` references (Checked (exe bytes)) repointed; the list's row count 9 (`0x1403656EF`), so it scrolls; the values array 16 bytes (`0x140365390`); our row's value cleared when the screen opens (hook on `0x140365580`, prologue checked). Our texts through a hook on the text lookup `0x1403AD9A0`.
- The row opens nothing yet (next version: our page).

### 2026-11-13: Stage 38 (testing branch: KH1 air swing hop and speed)
Phase 2 (owner: "Finish Phase 2"). KH1's air swings hop by their row's height (20, finisher 40) under KH1's gravity and move at a constant 4 (finisher 12) toward the aim (KH1 `0x1402A68F0`, `0x1402AF960`, Checked (decomp); heights from `btltbl.bin`, Checked (files)).

- `win/combo_tables.rs` (was `atkp.rs`): after the table loader, Sora's `ptya` air rows 9 / 10 get height 20 and speed 4, rows 7 / 8 height 40 and speed 12 (jump = min = max, speed min = max). Assumption: KH2's row heights are arc heights (the OG rewrite). Not covered: KH1's 8 on the first air hit.
- Combo length checked against both decomps: KH2's rule and count are KH1's (3 + Combo Plus, the count 1 on the first press); no change.

### 2026-11-13: Stage 37 (testing branch: KH1 swing power on ATKP)
Owner's choice (Phase 2 damage): KH2's formula, each KH1 swing the nearest KH2 power, KH1's reactions.

- `win/atkp.rs` (combos = kh1): after KH2's table loader `0x1403F4C30` (prologue `48 89 5C 24 08`), the swing rows in the loaded ATKP table (`0x142AE57B0`, Checked (decomp)): 126, 127, 128, 131, 132 power 100; 129, 130, 133, 134 power 200 (KH1: plain swings power 0, finishers 4, ×2.0 on KH1's curve; Checked (files) `btltbl.bin`). Reactions and knockback stay KH2's (they match KH1's kinds; KH1 has no knockback field).

### 2026-11-13: Stage 36 (testing branch: KH1 hit, combo and trail windows)
Owner: "Finish Phase 2, and add the config menu". Phase 2 step: KH1's swing timing.

- `kh1_data::mset`: a motion's events (`+0x3C`): hit windows, combo window, trail, foot effects, sounds. Checked (files) against the sister project's reading.
- `kh2_formats::motion::MotionTriggers::write`: byte for byte with KH2's 123 trigger lists (Checked (files)).
- `kh1_assets::swing_triggers`: in each swing slot the Keyblade's hit window (range 10, ATKP kept) and trail (12) at KH1's frames, Sora's combo window (11) at KH1's (none on the finishers), every other trigger moved with the hit. `W_EX010.mset` is written again with these (16 bytes shorter than KH2's; the build refuses a longer one).
- Assumption: KH2's range 11 acts as KH1's combo window. Details: docs/combos.md.

### 2026-11-13: Stage 35 (testing branch: Remove the Keyblade-switch diagnostic)
Owner: "no crash!" (t34). The diagnostic hook on `0x140407DE0` (t31/t32, `win/itemcheck.rs`) is removed; the crash report (`win/crash.rs`) stays.

### 2026-11-13: Stage 34 (testing branch: KH1 model: motion set under KH2's size)
Owner: "bro the game is still crashing when switching keyblades lets fix this now", then with `model = kh2` (combos kh1): "no crash". So the motion set's size (3.4 MB with the KH1 model, KH2's 2.6 MB) is the cause. Assumption: an area heap (default `0x142A0F7B0` = 0x280000, Checked (decomp)) that a bigger file overruns.

- `convert::write_motion`, new skeleton: two IK helpers (root, travel) instead of the template's 11-53; travel curves on helper 1. Fixes travel pointing at helper 52 in templates with fewer helpers.
- Rotation tolerance per bone from the farthest joint it carries (0.12 units).
- `fit_hermite`: a pass removing keys the neighbours make needless; tangents on a 1/1024 grid, so most share one value (the fit checks with the rounded tangents).
- KH1 model motion set 3.43 MB to 2.39 MB (KH2's 2.61 MB); every joint within 0.67 units of the written pose. Checked (files).

### 2026-11-13: Stage 33 (testing branch: KH1 swings in KH2's own swing slots)
Owner: "game crashed take the log" (t32): the Keyblade-switch crash. It does not happen with `combos = kh2` (owner, t31 build). The object with the overwritten collision list is at the same heap address each run (t31, t32 logs), so the cause is in the files we write for the combo, not the model.

- `kh1_assets::SWINGS`: KH1's motions are written into KH2's swing slots (151 ← 98, 152 ← 99, 153 ← 100, 154/155 ← 101, 181 ← 102, 182 ← 103, 183/184 ← 104, the t12 row mapping), each keeping its slot's own triggers, instead of being added at 210..216.
- `W_EX010.mset` is no longer written (a build removes one left by an older build): the Keyblade plays KH2's own motion of the same id. The `ptya` row patch and the table loader hook (`win/combos.rs`) are gone; nothing is hooked for combos.
- With `model = kh1`, the same slots hold KH1's motions on KH1's skeleton (`combos = kh1`) or KH2's swings converted (`combos = kh2`).
- Assumption: the crash came from the longer Keyblade motion set (loaded again on a switch) overrunning its room. Not checked in the decomp.

### 2026-11-13: Stage 32 (testing branch: Keyblade-switch crash: name the object)
Owner: "crashed" (t31), then with `combos = kh2`, `model = kh2`: "no crash". So it comes from the KH1 combo (the KH1 model is not needed: the crash came before it).

t31's log: the walk `0x140407DE0` runs over every object (`0x140407760` loops `0x1403BF4F0`, Checked (decomp)); it crashed on an object that is not Sora, whose collision list (`+0xAB8`) holds no collision data (count over 256, bytes like mesh data): memory reused after the list it pointed at was freed. Assumption: the old Keyblade, still with an attack on.

- `win/itemcheck.rs`: the log line also gives the object's objentry id (`+0xC`) and its own list (`+0xAB0`) next to the one in use.

### 2026-11-13: Stage 31 (testing branch: Keyblade-switch crash: log the item id)
Owner: "still crashes, pull the log yourself never ask me again". t30's log: the fault came as a stack overflow inside the crash report, so the id was lost. The collision lists of `P_EX100.mdlx` and nine Keyblade models (`W_EX010`, `_10` … `_60`, `_A0`, `_U0`) have no entries of types 5 or 14, and no motion set entry holds a collision list. Checked (files). So the list `0x140407DE0` walks (object `+0xAB8`) is set at run time.

- `win/itemcheck.rs`: hooks `0x140407DE0` (prologue `40 55 41 56 48 81 EC C8 00 00 00`, Checked (exe)). Before the original runs it walks the same entries and logs any item id the item table lacks: the object, whether it is Sora, the entry's bytes, `+0xCF0`, `+0x9F0` and the object's vtable. Once per case. Temporary diagnostic; runs on attack frames only. The crash itself is unchanged.

### 2026-11-13: Stage 30 (testing branch: Crash report: the faulting function's stack words)
Owner: "you can open the camp menu, switching keyblades crashes the game". t29's report: a read of 0x2 at 0x1403B68E0 (in 0x1403B68B0, which looks an item id up in the item table by bsearch and reads the row without checking it was found), called from 0x140407EBC (in 0x140407DE0, which walks Sora's collision entries of types 5 and 14 while an attack is on and looks up each one's item: entry +2 for type 5, else Sora +0xCF0). Checked (decomp). Same place as the keyblade-switch crash before the KH1 model. The id itself isn't in the report.

- `win/crash.rs`: also logs the first 16 stack words raw. 0x1403B68B0 saves the caller's rbx, which holds the item id, at rsp+0x30. Checked (exe bytes: `40 53 48 83 EC 30`, the caller passes `mov ecx, ebx`).

### 2026-11-13: Stage 29 (testing branch: KH1 model: a smaller motion set)
Owner: "entering the camp menu crashes the game again" (t27). Suspect: the converted motion set was 9.8 MB against KH2's own 2.6 MB, and the camp menu crashed before on Sora's motion file (t14). Assumption until the t28 crash report says where it faults.

- `convert::write_motion`: Hermite keys fitted to the curve (`fit_hermite`: the samples' slope as each key's tangent, a key added where the curve misses a frame worst) in place of straight lines; a key's in and out tangent stored once; equal values and tangents shared.
- For a new skeleton (KH1 Sora), channels at the bone's bind value are left out of the starting pose, as KH2's own motions do (A300 sets 196 of 2,052; the rest play the bind). Rotation tolerance 0.002 to 0.004 rad.
- 79 motions: 9.8 MB to 3.9 MB. Read back, every joint within 0.91 units of the pose written. Checked (files).

### 2026-11-13: Stage 28 (testing branch: Crash report in the log)
Owner: "entering the camp menu crashes the game again" (t27, model = kh1). No address to go on, so the log now names crashes.

- `win/crash.rs`: a vectored exception handler that, on an access violation, illegal instruction, divide by zero or stack overflow, logs the code, the faulting address (as a Steam exe address), what was read or written, eight registers, and the first 16 exe return addresses on the stack. First 3 faults only; it only reads and logs, then KH2's own handling continues. Nothing per frame.

### 2026-11-13: Stage 27 (testing branch: KH1 player model: model, motions and the Config row)
Owner: "Lets see if we can have KH1 sora's player model be placed in KH2", then "B" (KH1's own 293-bone skeleton, every KH2 motion converted onto it, a Config row).

- `kh2_formats::mdlx_write`: KH2 model (BAR 4) and texture (BAR 7) writers in the layout of KH2 Sora's own `obj/P_EX100.mdlx`. Checked (files): Sora's mesh written back reads to the same triangles; textures read back through our reader.
- `kh1_assets::player_model::build`: KH1 Sora (293 bones, 9 meshes, 7 textures) as `P_EX100.mdlx`; KH2's skeleton data and collision list kept, their bone numbers moved to KH1's bone at the same place (`BONE_MAP`, each within 12 units after height scaling, Checked (files)). KH1's HD textures as `remastered/obj/P_EX100.mdlx/-0..-6.dds` (Assumption: OpenKH serves them).
- `player_model::build_mset`: all 79 KH2 Sora motions posed by KH2's evaluator, moved onto KH1's bones by `kh1_data::retarget`, written for 293 bones (read back within 0.62 units, Checked (files)); KH1's swings 98-104 at slots 210-216 from `kh1_data::rig` (KH1's own bone pass, matched to KH1 in t24).
- Config: `model = kh1 / kh2` in kh2-kh1.ini; `kh1` builds the model, the converted motion set, `W_EX010.mset` and the HD textures on launch; `kh2` removes them.
- Not yet: Sora's motions outside `P_EX100.mset` (Reaction Commands' captures, Limits, world variants), cutscenes, the Keyblade's attach bone (unknown). Details: docs/kh1-player-model.md.

### 2026-11-13: Stage 26 (testing branch: KH1 player model, step 1: read KH1 Sora's mesh)
Owner: "Lets see if we can have KH1 sora's player model be placed in KH2", then "B" (KH1's own skeleton; KH2's motions converted onto it).

- Plan in docs/kh1-player-model.md (5 steps).
- Step 1: `kh1_data::mdls::parse_mesh` reads KH1 Sora's meshes and textures (layout after OpenKH's `OpenKh.Kh1.Mdls`, Apache-2.0, credited; our own code). `xa_ex_0010.mdls`: 9 groups, 5,182 vertices, 2,828 triangles, 7 textures; all single-weight.
- Checked: files (the mesh drawn offline on KH1's idle and swing 98 is whole). No change in game yet.

### 2026-11-13: Stage 25 (testing branch: KH1 swings: the lean on KH2's proportions)
Owner: "B" (KH1's timing, swing path, travel and hit frames, with the lean and spread scaled to KH2's proportions; not 1:1).

- Measured over every frame (test `dump_kh2_vs_kh1_extremes`): KH2's own attacks lean the trunk median 35° / 95th percentile 60° (max ~63°); KH1's on KH2 46° / 68° (max 102°, swing 1). Thigh lift was already within KH2's range. Checked: files.
- `convert::soften_lean` maps the lean (46→35, 68→60, 102→65), tilting pelvis and upper body about the hips. The legs keep their turns and the lowest foot stays put. After: lean 35° / 60°, hip bend 97° / 135° (KH2: 97° / 132°).
- Not checked in game.

### 2026-11-13: Stage 24 (testing branch: KH1 reader 1:1 with KH1's own poses)
Owner (t23, video): "still very funky looking".

Against the kh1-posedump recording (test `kh1_truth`) the KH1 reader now matches KH1 within 0.1–0.2 units on every bone and frame of the idle and swings 98, 99, 101–104 (was 7–55):
- KH1 key tangents are per 1/256 frame (`0x14038F820`); they were read 256× too small, flattening every curve.
- A one-bone aim (word mode 1) places the next bone at its bind offset (`0x1403900B0`).
- A child's offset is scaled by its parent's accumulated scale.
Checked: trace (the recording), decomp. Not checked in game.

### 2026-11-13: Stage 23 (testing branch: KH1 swings: the pelvis measured from KH1's own zero)
Owner (t22): "The T Pose looks normal. the rest of the combo looks how it did before".

- KH2 Sora's real mesh drawn offline on the converted poses showed the game's torn polygons. The pelvis took KH1 bone 0's turn from its bind rotation, but KH1 drives bone 0 by copying helper 3's rotation (word bits 0-1 = 2), whose zero is the body's facing: 109° off. Now measured from the helper's rest frame (`Inverse::set_torso_rest`). Checked: decomp `0x1403900B0`, offline mesh (the converted idle stands right; swing 98 holds together).
- The rest-pose test is off: the first ground swing is KH1's again.
- Remaining: edges stretch up to 15–22 at the deepest lunge frames, around the hips (KH2's own swing: 13). Not checked in game.

### 2026-11-13: Stage 22 (testing branch: test: KH2's rest pose in the first ground swing)
Test build. KH2's own `.mdlx` rest pose (bind), held still, plays as the first ground swing. If KH2's mesh looks clean on it (a T-pose), the rest's bone frames are the ones the mesh follows and the stretching is elsewhere; if the mesh twists, the transfer must turn bones from frames KH2's own motions use. Checked: nothing yet (the owner's look decides).

### 2026-11-13: Stage 21 (testing branch: KH1 swings: Euler forms like KH2's; KH1 ground truth)
Owner: KH1's swings on KH2 Sora are "stretched like CRAZY"; recorded KH1's own poses with kh1-posedump.

- Recording compared (test `kh1_truth`): KH1 itself puts 98's hips at 59 and lunges low mid-swing, as our KH1 reader does (within 0.7 idle, 7–30 most swing frames). Checked: trace.
- Converter: each bone's first frame takes the Euler form nearest A300's own, so KH2's motion blends (which mix the numbers) don't turn bones the long way round. Assumption: part of the stretching; not checked in game.

### 2026-11-13: Stage 20 (testing branch: kh1-posedump: F10 on its own thread, hooks logged)
Owner: "i pressed f10 twice" (nothing recorded). The tool read F10 only inside the hooked skeleton passes. It now watches F10 every 30 ms on its own thread, and logs each hook's first call and every 3600th, so the log shows whether KH1's passes reach the hooks. Checked: nothing new (a test tool).

### 2026-11-13: Stage 19 (testing branch: first ground swing back to KH1's)
Owner (t17): the round-tripped A300 "looks exactly like KH2's base attack". The test is done: KH1 motion 98's slot holds KH1's first ground swing again (`ROUND_TRIP_FIRST_SWING = false`). Checked: files.

### 2026-11-13: Stage 18 (testing branch: kh1-posedump: KH1's own poses as ground truth)
Owner: "Yes i will run it, and please feel free to use any overlapping code from the sister mod if it speeds things up, lets get Phase 2 finished".

- New test tool `crates/kh1-posedump` (not part of the mod; CI builds `tools/kh1-posedump/kh1-posedump.dll`). It hooks KH1's skeleton pass `0x140391C70` (prologue `4C 8B DC 53 56 41 54`) and the ground-IK pass `0x140392560` (`4C 8B DC 55 53 41 54 41 57`). F10 records Sora's world and local bone matrices and his motion's joint words to `kh1-posedump.bin`.
- Checked: decomp (instance `+0x1B0/+0x1B4/+0x1B8`, handle table `0x142EE3980`), exe bytes. The sister notes' `0x140391E20` / `0x2EE4730` are for another KH1 build (bytes differ). Notes: docs/kh1-posedump.md.

### 2026-11-12: Stage 17 (testing branch: keyblade motions for KH1 swings, round-trip test)
Owner (t16, video): "the swings are still off. Also, the game crashed when switching keyblades".

- The keyblade motion set `obj/W_EX010.mset` mirrors Sora's 839 slots (checked, files) and had nothing at 210–216: the keyblade vanished in KH1 swings, and switching keyblades crashed (link assumed). The build now writes it too, with each new slot a copy of the replaced KH2 swing's keyblade motion. Removed with combos = kh2.
- Test build: the first ground swing's slot holds KH2's own A300 run through the converter, to tell in game whether the converter or the KH1 pose transfer is at fault.
- Non-root bones take the pose's offset again (same for KH1 swings; KH2's own motions need it).
- Checked: files (keyblade set built and checked on the PC: KH2's 839 entries unchanged, A300..A333 copies at 840..867). Not checked: in game.

### 2026-11-12: Stage 16 (testing branch: KH1 swings: curves KH2 actually plays)
Owner (t15): "he's stretching the same exact way. also the game crashed". The t14 video shows Sora holding one bent-over pose through every KH1 swing while only his position moves.

- A channel now gets either a starting value or a curve, never both. KH2's own motions never give one channel both (A300: 196 starting values, 161 curves, no overlap; checked, files). Holding the starting value is the likely cause of the frozen, bent pose (Assumption from the video).
- Keys are Hermite (type 2), as all 1,145 of A300's are, with tangents equal to the slopes either side, so the curve is exactly our lines. KH2's tangents are value per key-time unit (checked: A300's tangents over its slopes, median 1.0000, 716 keys).
- Not checked: in game. The crash left an empty CrashDump.dmp, so no address yet.

### 2026-11-12: Stage 15 (testing branch: KH1 swings: the key-time count)
Owner (video, t14): "he's still stretching like crazy".

- Header `+0x10` of an interpolated motion is the length of its key-time table (checked: all 89 of KH2's own Sora motions). The writer kept A300's 27 while ours use 48–80 times; KH2 most likely searched only the first 27, so most keys landed on the wrong times. Now set to our table's length.
- Rotations of every bone now checked to play back (test `rotations_play_back`, worst 0.013 rad), not only joint positions.
- Checked: files. Not checked: in game.

### 2026-11-12: Stage 14 (testing branch: camp-menu crash and stretched swings)
Owner: "soras animations are really bad he stretches like crazy. the game also crashed" / "the game crashes when entering the camp menu".

- Crash: the build rewrote `P_EX100.mset` with a private copy of every entry's data but kept KH2's `duplicate = 1` marks, so KH2 never prepared those copies and the camp menu read an unprepared offset as a pointer (`0x1402FEB20`, `call [rax+0x30]` after `0x1403E6230`, read of `0x4EC7`). Now `convert::extend_bar` keeps KH2's file byte for byte (moved down by the longer table) and appends our motions; our DUMM slots copy KH2's. Checked (crash dump, files); that KH2 skips duplicate entries is an Assumption that fits the dump.
- Stretch: A300's joint table has four two-bone IK chains and matrix-to-rotation flags whose targets come from A300's inverse curves; ours have none, so KH2 pulled the limbs to rest targets. Our motions now clear every joint flag and carry no external effectors. Non-root bones keep KH2's bind offsets. Checked (files; test `kh2_bone_lengths_hold`). In-game look not yet checked.

### 2026-11-12: Stage 13 (testing branch: combos kh1: Sora's plain combo rows play KH1's swings through KH2's own picker)
- The owner (chat, 2026-11-12): "nothing crashes pull the log and finish phase 2". The t12 log: the build ran (7 KH1 motions, 80 ms) and the game played on with the bigger motion set. Phase 2 step 2. Checked (decomp): Sora's `ptya` set is his `+0xD50` (PARTY constructor `0x1403D5840`), read by the selector `0x1404028D0`, checked by `0x140402750` (ability, air bit, combo stage: count `+0xD74` against length `+0x200` / `+0x201`), walked by `0x140402C50` (first valid row not playing; fallback ids 5 / 9); KH1's pickers `0x1402A6EE0` / `0x1402A6C70` work alike (first marked row in order not playing; finisher at the count reaching the length; fallback 13 / 18). Checked (files): Sora's 37 KH2 rows (`00battle.bin`) and KH1's 66 (`btltbl.bin +0xA9F0`). Change (`combos = kh1`): `win/combos.rs` hooks KH2's table loader `0x1403F4C30` (first bytes checked); after it, the plain rows' motions in Sora's set become KH1's (ids 4 / 5 / 6 → 211 / 210 / 212, finishers 2 / 3 → 213, air 9 / 10 → 214 / 215, air finishers 7 / 8 → 216), each only if it still holds KH2's motion, and only when this launch's build made motions 210..216. Ability rows, windows and order stay KH2's (KH2's ability moves join KH1's combo). Assumptions: KH1 request `0xC8 + n` plays motion `98 + n`; Panacea serves the built motion set (the first swing shows it: motion 210 in the trace); KH1's target tests near KH2's windows; KH1's combo length; A300's hit and combo windows on every KH1 swing for now. Not checked in game. Per frame: nothing (load time).

### 2026-11-12: Stage 12 (testing branch: the build step: KH1's combo motions as KH2 motions, built into the mod folder)
- The owner (chat, 2026-11-12): "okay actually work on Phase 2 now". Phase 2 step 1 of `docs/combos.md`. Change: `kh1_assets::convert`: a KH1 motion as a KH2 interpolated motion: KH1's pose each frame (`kh1_data::rig`, t11), its travel (helper H10) off the body, the body onto KH2 Sora's 228 bones (`kh1_data::inverse`, the sister project's), local Eulers / offsets with reduced linear keys, written on KH2's A300 as the template (its IK helpers, joint table, bounding box and root block kept; no constraints), KH1's travel on KH2's travel helper (joint 52, A300's 150 on it, Checked (files)). `build_mset`: KH2's `P_EX100.mset` with KH1's ground combo 98..101 and air combo 102..104 added as KH2 motions 210..216 (battle slot; A300's triggers until KH1's windows are built). Checked (files) on the owner's install: played back by KH2's evaluator within 0.4 of the retargeted pose at every joint, travel matched (`tests/local_convert.rs`); KH2's 839 slots byte-identical in the rebuilt BAR; 3.4 MB, 0.5 s. The DLL: with `combos = kh1`, Panacea's `OnInit` builds `mod\\kh2\\obj\\P_EX100.mset` (and `kh2-kh1-build.txt`, its stamp) when the stamp differs; with `combos = kh2` it removes them. Assumptions: Panacea serves the loose file in place of the game's; `OnInit` runs before KH2 loads Sora. Nothing plays these motions yet (step 2). Per frame: nothing (launch only).

### 2026-11-12: Stage 11 (testing branch: the build step: KH1's whole skeleton pass offline (helpers, aims, two-bone IK))
- The owner (chat, 2026-11-12): "okay actually work on Phase 2 now". Phase 2 step 1 (`docs/combos.md`): KH1's swings as KH2 motions needs KH1's pose at every frame, and KH1 Sora is driven by 11 helpers through aims and two-bone IK (the sister project's `docs/kh1-anim-slots.md` §1, re-read in the KH1 Steam decomp here). Change: `kh1_data::mset` reads the rest of a motion (joint words `+0x14`, the helper table `+0x30`, helper channels `+0x24`, constant channels `+0x38`, Checked (decomp) `0x14038F550`); new `kh1_data::rig::pose` is KH1's skeleton pass offline (bind + constants, helpers, the bone pass `0x1403900B0` by joint word: FK / aim / copy, one-bone aim, two-bone IK `0x14038FC20` with its bend flag, pole and twists); ground lift and look-at left out (they need the game's world). Tests: the IK end on its target, lengths kept; the aim. `kh1-assets pose <folder> <motion>` dumps a motion's poses; run on the owner's files: the idle stands on its foot helpers (about 145 tall); 98..101 travel forward with H10, feet helpers with them; bones rigid but bone 3 (placed at helper P6 by design). Assumption: KH1's multiply order (taken from what the solver needs to mean). The DLL is unchanged. Per frame: nothing.

### 2026-11-12: Stage 10 (testing branch: the build step's readers: both Soras' motions and skeletons from the player's install)
- The owner (chat, 2026-11-12): "Move onto phase 2"; answers: "feel free to copy the code" (the sister project's format readers), "Yes, use the mod folder", "Join KH1's combo" (KH2's equipped ability moves join KH1's combo, for a later version). Phase 2 step 1 of `docs/combos.md` begins with the asset build (`docs/asset-build.md`). Change: `crates/kh2-formats`, `crates/kh2-anim`, `crates/kh1-data` copied from `KH2-Combat-in-KH1` testing (HD archives and cipher, BAR, KH2 motions and skeletons, KH1 packages, motion sets, models, retargeting); its failing `bake::continuous_angles_take_the_short_way` (failing there too, its KH2→KH1 bake, unused here) marked ignored. New `crates/kh1-assets`: KH2's packages (`kh2_first..sixth`, the backup copy first), and `scan`, which reads KH1 Sora's `xa_ex_0010.mset` / `.mdls` and KH2 Sora's `obj/P_EX100.mset` / `.mdlx`; the `kh1-assets` tool prints it. Checked (files), the owner's install through the tool: KH1 118 motions (7,440 frames), 293 bones; KH2 839 motion-set entries, 228 bones. The DLL is unchanged (it doesn't build anything yet). Per frame: nothing.

### 2026-11-12: Stage 9 (testing branch: movement kh1: the early-release hop is KH1's (6.06 high, 5 frames up))
- The owner (chat, 2026-11-12): "pull the kh2 trace, finish phase 1 and 0". The t8 trace, Checked (trace): jump 190, High Jump 290, Valor's own 235 / 585 / run 12 (t5..t7 as meant); KH1's steering +0.8 a frame to 8, Valor's KH2 easing (t8 as meant); walking off a ledge already KH1's (from rest, KH1's gravity, sideways 8); the early-release cut in KH1's window with KH1's fall after it, but its hop rose 5.10 (KH2's), where KH1's is 6.06 (`T = 5, h = -6.059` in the KH1 traces; KH1 `0x1402A7B30` → `0x1402AF8F0 (actor, 5.0)`, Checked (decomp)). KH2's hop height is `0x142A243D8` (set at runtime), handed on by `0x1403CB680`, Checked (decomp). Change: `win/arc.rs`'s launch wrapper: on base Sora a launch of exactly that height gets KH1's hop (time to apex 5, height `g/2 · 25`, `kh1::hop_height`, tested). Assumption: Sora's hop passes through `0x1403CBC30` / `0x1403CBB00` (a log line the first time says so). Not checked in game. Per frame: nothing new.

### 2026-11-12: Stage 8 (testing branch: movement kh1: KH1's air steering on base Sora)
- The owner (chat, 2026-11-12): "Finish phase 0 and do finish phase 1". Checked (trace, the owner's KH1 traces): KH1's air steering adds 0.1 × the stick's speed a frame (+0.8 at full tilt) up to the run speed 8 and keeps a faster speed without adding to it; let go, ×0.95 a 30 Hz frame. Checked (decomp): KH1 `0x1402AF6A0` (`v += dir × accel × speed`, length kept to max(old, run)); KH2 `0x1403B7AD0 (actor, &out, step, keep, drag)`: held, Sora's `+0x20` eases toward `+0x10` × `+0x1C` by keep; let go, × drag; out = velocity × step; his plain air moves pass 0.9 / 0.95 (`0x1403CB360`) once a 30 Hz step. The drag is the same in both (0.95 a 2-frame step). Change (`movement = kh1`): `win/airsteer.rs` wraps `0x1403B7AD0` (first bytes `48 8B C4 48 89 58 08` checked): on base Sora's plain call (0.9 / 0.95) with the stick held, his `+0x20` and the step's move are KH1's (`kh1::air_steer`, once per 60 Hz frame of the step, tested against the trace). Other values (KH2's own moves) and Drive Forms keep KH2's. Assumption: `+0x10` is a unit direction. Not checked in game. `docs/movement.md`. Per frame: one compare per air-control call; the steer only while Sora steers in the air.

### 2026-11-12: Stage 7 (testing branch: movement kh1: any KH2 High Jump level is KH1's High Jump (290) on base Sora)
- The owner (chat, 2026-11-12), answering "KH2's High Jump at movement = kh1: (a) any KH2 level gives KH1's 290, or (b) each KH2 level keeps its own KH2 height": "1. A". Checked (decomp): KH2 asks the jump height of `0x1403B59B0 (actor, &motion)` and `0x1403B5A40 (actor)`: Sora's `+0x130` (his `prty` row's, KH1's 190 since t5), or with a High Jump level (`0x140401680`) that level's `fmab` row height (`0x1403E92D0`) and the flip motion 201. Checked (trace): KH1's High Jump is 290 (`h = -290`, `T = 34.592`). Change: `win/highjump.rs` wraps both (first bytes checked): for base Sora (`sora::is_base_sora`, t6) a height other than his `+0x130` (a High Jump's) becomes 290. `fmab` isn't changed: the Drive Forms read it too (answer 2a). Not changed: the High Jump's motion (KH2's flip 201; KH1's own High Jump motion waits for the animations). Assumption: these two are every way KH2 reads the jump height (both callers lists read: `0x1404222E0`, `0x140422630`, `0x1403D78D0`, `0x1404027F0`). Not checked in game. Per frame: nothing (on a jump).

### 2026-11-12: Stage 6 (testing branch: movement kh1: Drive Forms keep KH2's jump and fall)
- The owner (chat, 2026-11-12), answering "Drive Forms: (a) keep KH2's jump, or (b) use KH1's jump": "2. A". Change: `win/sora.rs` (shared by the movement systems): Sora is `0x142AE9A28`'s object, base Sora when his movement block's `prty` row pointer `+0x148` (stored by `0x14040A480`, Checked (decomp)) is `prty` row 1, Sora's own. `win/arc.rs`: KH1's gravity and fall cap only on base Sora; a Sora built on another row keeps KH2's fall cap (and logs it). `win/prty.rs` reads the row through it (no change: only row 1 is written). Assumption: every Drive Form loads a row other than 1 (the log line on a Sora built on another row shows it; the forms not checked in game). `docs/movement.md`. Per frame: one more compare per arc call.

### 2026-11-12: Stage 5 (testing branch: movement kh1: KH1's jump height and turn rate in Sora's prty row)
- The owner (chat, 2026-11-12): "Both traces are done" (KH2 t4 trace, three KH1 traces). Read, Checked (trace): KH1 Sora's jump height 190 (290 with High Jump: `h = -190, T = 28.0` / `-290, 34.592`), turn rate π/16 (0.196 a frame at most), air acceleration 0.1 and drag 0.95 (+0.8 a frame from rest; ×√0.95 a frame let go), run 8 / walk 2 as KH2's. KH2 Sora's row 1: walk 2, run 8, jump 185, turn 0.262 (t3 trace). t4 Checked (trace): the launch's apex time 27.6 at 185 (KH1's gravity), the fall 0.4846 a frame² (KH1's); KH2's physics steps at 30 Hz at 60 fps. Change (`movement = kh1`, Steam): `win/prty.rs` hooks KH2's pref setter `0x1403E9360` (first bytes checked) and, after it, writes KH1's jump 190 and turn π/16 into Sora's `prty` row 1 (only if it holds KH2's 2 / 8 / 185 / 0.262), so KH2's own `0x14040A480` gives them to Sora. `kh1.rs`: the trace's numbers (tested against the traces). `win/arc.rs`: its first-use log line now says launch and fall separately (t4 printed only the first). Not yet: KH1's air steering (accel 0.1 / drag 0.95, a wrapper on KH2's `0x1403B7AD0`), the walk-off fall, KH2's High Jump at KH1 (a question to the owner). `docs/movement.md`. Per frame: nothing (load time).

### 2026-11-12: Stage 4 (testing branch: movement kh1: KH1's gravity and fall cap on Sora's jump and fall arc)
- The owner (chat, 2026-11-12): "Finish phase 0 and do finish phase 1". Phase 1, first system: the arc. Checked (decomp + exe, Steam KH1): KH1's arc is KH2's curve (the same rise, time to apex and fall formulas, Checked (decomp) both) with gravity 0.48469388 (KH1 `0x1402AFDA0`, `0x1402AF6A0`, RVA `0x3E9D14`) and a fall cap of 20 a frame (RVA `0x42F968`); KH2's is 20/49 (RVA `0x5CBD84`, one constant every object reads, so left alone) and Sora's `+0x138`. Both games' frame step counts 60 Hz frames (KH2 `0x140717480`, KH1 `0x14233FBDC`, Checked (decomp)): no conversion. Change (`movement = kh1`, Steam only): `win/arc.rs` wraps KH2's own functions, first bytes checked, all or nothing: Sora's constructor `0x140405030` (his `+0x138` = 20), the launches `0x1403CBC30` / `0x1403CBB00` (the time to the apex again with KH1's gravity), the steps `0x1403CB100` / `0x1403CB360` / `0x1403CB500` (past the apex, the frame's drop again with KH1's gravity, capped by `+0x138`). Any object but Sora, and `movement = kh2`, run KH2's functions untouched. `kh1.rs`: the constants and KH1's time to the apex (tested). Not yet: KH1's jump height, air acceleration and drag (KH1 fills them at runtime: a KH1 trace reads them), the walk-off fall (`0x1403B4780`). Assumptions: these five functions are Sora's arc in every jump and fall (the log says when each first runs); in a Drive Form Sora is the same object, so the forms get KH1's arc too (a question to the owner). Not checked in game. `docs/movement.md`. Per frame: a pointer compare per arc call; the recompute only while Sora falls.

### 2026-11-12: Stage 3 (testing branch: the trace: Sora each frame, read only, to settle KH2's tick rate and Sora's fields)
- The owner (chat, 2026-11-12): "finish phase 0". Phase 0 steps 3 and 4 of `docs/ROADMAP.md`. Change: `win/trace.rs`: with `trace = on` in `kh2-kh1.ini`, F10 starts and stops a recording of Sora, one row a game frame (frame, clock, Sora's pointer, `+0x70` and `+0x670` positions, the `prty` movement block `+0x128..+0x134`, `+0x180`, `+0xDE0`), written to `kh2-kh1-trace-N.csv` when it stops (cap 18,000 rows). It runs from Panacea's `OnFrame` export and reads memory with `ReadProcessMemory` (a bad pointer gives an empty cell, never a crash): no hook, nothing in the game changed. Off (the default), one flag check a frame. Sora: KH2's `YS::SORA` constructor `0x140405030` stores him at `0x142AE9A28`, Checked (decomp + exe RTTI); the movement block layout Checked (decomp) (`0x14040A480`); the other fields are Assumptions the trace checks (`docs/kh2-sora.md`). An ini from an older version gets this version's new rows added. Assumption: Panacea calls `OnFrame` in KH2 as in KH1. Per frame: one flag check (off).

### 2026-11-12: Stage 2 (testing branch: the foundation: the Steam build check, byte-checked hooks, a KH2 / KH1 setting per system)
- The owner (chat, 2026-11-12): "Let's put KH1 combat in KH2, feel free to start, give a roadmap and begin working on it". Phase 0 step 2 of `docs/ROADMAP.md`. Change: `win/build.rs` tells Steam from Epic by the exe's PE link stamp (Steam `0x669E384A`, Epic `0x669E44D8`, Checked (exe), `docs/sources.md`); on any build but Steam the mod logs that and changes nothing. `settings.rs`: `kh2-kh1.ini` next to the game (written on first launch), one `kh2` / `kh1` row per system (movement, combos, defence, mp, magic, abilities, camera), all `kh2` by default; read once at start and logged. No row does anything yet: each starts working with its system's version. `win/hook.rs`: the hook installer (adapted from the sister project's): refuses to install unless the function's first bytes match what we expect (at least 5); also a checked byte patch and a checked call redirect. No hook is installed in this version: nothing in the game changes. Also `docs/kh2-tables.md` (KH2's table loader `0x1403F4C30` and where it keeps `atkp`, `ptya`, `plrp`, `pref`'s parts, Checked (decomp)). Assumption: KH2's tick rate on Steam (open, next). Per frame: nothing.

### 2026-11-12: Stage 1 (testing branch: the repo's start: the loader, the build and the tester workflow)
- The owner (chat, 2026-11-12): "lets bring KH1's combat into KH2"; asked to set up the testing branch by adapting the sister project's scaffold (its tester scripts, Windows build and doc layout; none of its combat code or data). Change: `crates/kh2-hook`, a 64-bit DLL (`kh2-kh1.dll`) that Panacea loads from `<mods>\kh2\dll\`. In `KINGDOM HEARTS II FINAL MIX.exe` only, it writes `kh2-kh1.log` next to the game (the version, the build stamp, KH2's base and the exe's PE link stamp) and does nothing else: no hooks, no memory changed. In any other exe it does nothing. Assumptions: Panacea loads a KH2 mod's `dll/` folder and calls `OnInit` as it does for KH1 (from the sister project's notes; not checked for KH2); the PE link stamp tells the Steam and Epic builds apart (not checked: no KH2 exe in this session). Also: `.github/workflows/build-testing.yml` (builds and commits `kh2-kh1.dll` on every source push to testing), `mod.yml`, `tools/testers/` (`waiting.py`, `threads.py`, `version.py`, adapted from the sister project), and the docs (`docs/design-philosophy-instructions.md`, `engineering-rules.md`, `systems-to-port.md`, `tester-requests.md`, `tester-requests-archive.md`). Per frame: nothing.

