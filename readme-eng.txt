GameFeel Kit — usage guide
==========================

GameFeel Kit (internal name: GameFeelKit) is a procedural game feel toolkit for platformers in GDevelop.
Version 1.6.0. No sprites, Particle Emitter, images or sounds are required: everything is drawn and computed by the extension itself.

1. Setup
--------
- Open your project in GDevelop.
- Install the GameFeel Kit extension into the project. Only the extension is exported; the demo scene is not part of the package.
- Enable the standard PlatformerObject and Tween behaviors on your player object.
- Add these GameFeel Kit behaviors to the same player: Toon, Jelly, AirLean, GroundBrake, IdleBreath, JuiceFX, ScreenShake and JuiceBusy.
- In the inspector, set the Tween / PlatformerObject behavior parameters to the actual behavior names used on the object.

2. Quick start
--------------
At the start of the scene, call one action on the player object:
  Apply Snappy Preset  — tight, responsive feel;
  Apply Soft Preset    — soft and absorbent;
  Apply Cartoon Preset — pronounced cartoon squash-and-stretch.
It sets the numbers in the behaviors once. The heavy / bouncy / minimal presets were intentionally left out: these three are enough.

3. Behaviors
------------
Toon — jump and landing squash/stretch, wall bonk, shake on hard landings.
Jelly — springy wobble while running; call Kick when movement starts.
AirLean — leans in the direction of travel in the air; Pulse is available for manual use.
GroundBrake — squash and tilt when braking; yields to Wall Bonk.
IdleBreath — subtle breathing while standing still.
SurfaceBonk — put it on a wall or floor with Tween and call React on impact.
PopIn — the object appears small, pops up and falls to the nearest ground; call ProbeGround with a group of ground objects.
Blink — StartBlink / StopBlink plus IsBlinking and Blink time left states.
JuiceFX — procedural raycast shadow and dust on jump, landing and footsteps.
ScreenShake — Shake, Configure and Zoom punch; amplitude and duration are set in the inspector.
JuiceBusy — shared coordinator: Claim / Release, PauseAll / ResumeAll and presets.

4. Conditions and expressions
-----------------------------
- Is juice busy — true while the object is occupied by a GameFeel Kit effect.
- Juice time left — remaining seconds of the shared lock.
- Are juice effects paused — true while effects are paused.
All of them look for the JuiceBusy behavior on the given object.

5. Manual actions
-----------------
- Toon squash (Strength, Duration) — forced squash/stretch.
- Jelly kick (Strength) — wobble on demand.
- Air lean pulse (Side, Strength, Duration): Side -1 left, 1 right, 0 follows movement.
- Dust burst (Count, Direction): Direction -1 left, 1 right, 0 both directions.
- Zoom punch (Strength, Duration) — short camera zoom impact.
- Pause all juice / Resume all juice — pause and resume all effects.

Zero in a numeric argument means "use the value from the object property".

6. Zoom punch on landing
------------------------
ScreenShake has Zoom punch on hard landing (enabled by default), Zoom punch strength (0.06) and Zoom punch duration (0.18).
When Toon detects a hard landing, it triggers the shake and additionally a zoom punch. Disable Zoom punch on hard landing if you only want the shake.
