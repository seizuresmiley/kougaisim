# Changelog

## 2026-12-11 — JA/EN toggle, BPM input, dim UI, camera controls removed

- Japanese/English toggle （日本語|EN) on start/pause panels and HUD,
  defaulting to browser language. All UI strings switch; in-world
  signage stays Japanese.
- BPM is a user input in Edit scene (40–300, steppers), independent
  of the YouTube song. Wrist twist, flashing, crowd bounce and synth
  kick follow it.
- HUD/controls fade to 38% after 2.5s idle during play; brighten on
  interaction, pause or menu.
- Camera switch, look joystick/drag-look and camera key removed;
  fixed venue view. Movement stick spawns anywhere on the canvas.

## 2026-12-11 — Guard speed, flashlight fix, venue S/M/L

- ★5 guards chase at exactly player speed (5.3).
- Guard chase speed also ramps the longer the light stays out
  (+0.04/s, max +0.9, capped at player speed, decays when lowered).
- Flashlight cones point forward from the guard's torch hand, not
  backward out of their ass.
- Venue size is now three presets — Small （狭い 62%), Medium （標準
  100%, default), Large （ドーム級 145%) — replacing the slider.

## 2026-12-11 — Wanted tuning + map size

- Guards: one to start, second joins at ★3, two is the hard cap
  (sandbox too). Chase speed 1.9 at ★1 rising to 4.85 at ★5 — way
  slow at low heat, never faster than the player (5.3), sluggish
  turning at low stars.
- One touch at any star level slams you and ends the run.
- Heat builds slowly while carrying the assembled fan dark; only
  disassembling cools you off.
- 会場サイズ / Map size slider in Edit scene （狭い 62% to ドーム級
  145%), live-resizing floor, walls, stage, crowd and bounds.

## 2026-12-11 — Wanted mode (GTA star system)

- New game mode option in Edit scene: のんびり Sandbox (default) or
  ★ 警備 Wanted.
- Wanted: score while the light is out (+50/s at ★0 up to +300/s at
  ★5) while heat climbs a 5-star system. Brighter 孔雀強度 heats
  faster; guards chase faster and reinforcements arrive as stars rise;
  heat drains slower the more stars you carry.
- 分解する disassembles the fan to hide and lose heat (2.5s); holding
  it dark in hand barely cools at all.
- Caught below ★5: shoved down, light forced off. Caught at ★5: the
  guard hoists you overhead and slams you （ドーン！退場！). Game over
  shows final score, peak stars, light-out time, survival time.

## 2026-12-11 — Kujaku intensity slider

- 孔雀強度 slider in Edit scene: ペンライト級 (barely a penlight) to
  失明級 (blinding), through ちょい明るい / 光害 / まぶしい / 目が…
- Top end scales exponentially: venue-wide light spill, blown-out
  exposure, white wash over the screen, hardest in first person.
- Lowered or unassembled rig stays dark at any setting; dragging the
  slider while raised previews live.

## 2026-12-11 — Typographic OG card

- Link preview restored with a plain typographic card: title on dark
  background with a peacock emoji. og:image points at
  hasunosoraschoolidol.club/kougaisim/og.png (uploaded separately).

## 2026-12-11 — Flat semicircular fan, wrist twist

- The gadget matches the real thing now: a flat semicircular fan of
  11 modified penlights in a single plane, radiating from sockets along
  the curved edge of a half-disc base, gripped from below in one hand.
  Not a bouquet.
- Raised overhead it twists side to side around the wrist, flick and
  dwell on the beat, instead of spinning around the vertical axis.
- Assemble step, dark-in-hand, and member colors kept; oshi color sits
  at the fan's center.
- No vertical penlight-style handle: the half-disc base sits directly
  in the fist, gripped from below.

## 2026-12-11 — Hand-held peacock, assemble step, plain-text preview

- The peacock light is hand-held now, as it should be: 17 modified
  penlights taped around one grip in a fixed splay. No back rig,
  no fanning open.
- New 組み立てる (Assemble the light) button with a 10-second load bar.
  Once assembled, the bundle sits dark in your hand.
- Pressing 光害 raises it overhead, flashing and twisting back and
  forth around the vertical axis on the beat. Press again to switch
  off and lower it.
- Link preview is plain text now; the generated preview image was ass
  and has been removed.

## 2026-12-11 — Packed crowd, slim penlights, OG preview

- Crowd density slider （観客密度） in Edit scene, from ガラガラ to
  ぎゅうぎゅう; default floor is properly packed (~247 fans on desktop).
  Fans hold home spots, part around you and security, then shuffle back.
- Penlights slimmed to realistic proportions across the crowd, your
  hand pen, and the peacock feathers.
- The folded peacock rig is dark plastic now — no glow or flashing
  until raised.
- OpenGraph/Twitter preview: meta tags plus og.png (1200×630), so
  shared links to hasunosoraschoolidol.club/kougaisim look like something.

## 2026-12-11 — 3D live simulator

The game grew up and calmed down.

### Added
- Real-time 3D live house (three.js): stage with animated LED screen,
  sweeping beams, speaker stacks, barricade, and a penlight-waving crowd.
- The 光害 peacock rig: press the big 光害 button (or F) to raise a
  flashing fan of 22 modified penlights that unfolds from your back,
  colored from your member palette.
- Camera switching (視点 / C): venue camera and first-person.
  Drag to look around; left thumb moves, right thumb looks on touch.
- Jump (Space / ジャンプ button).
- STAFF guards who drift over to stare and complain when the rig is up.
  Ambience only — nobody gets ejected.
- Unofficial fan-made disclaimer on the start panel.

### Changed
- De-gamified: removed the lumens score, warnings, ejection, and
  win/lose loop. It is a live simulator now, in the spirit of
  HEROINES LIVE — being at the live is the point.
- Your oshi's member color now drives your happi and hand penlight.

### Kept
- Scene editor: YouTube song embed, 1–8 idols, per-member colors.
- Phone touch controls.

## 2026-12-11 — Scene editor

- シーン編集 menu from the start screen and pause: YouTube song input,
  idol count 1–8, per-member colors (12-color palette + custom picker).
- Member colors theme the crowd penlights, LED screen, and beams.
- Editor is a bottom sheet; the stage updates live while editing.

## 2026-12-11 — Pseudo-3D venue

- Rebuilt the flat prototype as a pseudo-3D live house viewed from
  behind the crowd: LED screen, five idols, truss beams, barricade,
  fans in 推し happi.
- Glass menu and HUD treatment.

## 2026-12-11 — Bring your own song

- Paste a YouTube link (watch, youtu.be, Shorts, live, Music, playlist,
  or bare video ID, start times respected) and play to your own song.
- Draggable corner player; restarts on entry, pauses with the game,
  loops if it ends mid-run.

## 2026-12-11 — Phone support

- Left-thumb floating joystick, right-thumb dash/bait buttons.
- Speeds and detection radius scale to smaller screens.
- Haptic buzz when caught.

## 2026-12-10 — Prototype

- First playable version: you are the 光害 guy in a live house.
  Grabbing penlights raised your lumens and security's detection radius.
  Spotlights, bait drops, dashing, hiding in the crowd,
  three warnings and 退場.
