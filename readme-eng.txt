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
- Put all passive surfaces the player walks on and lands on into one object group, for example `Platforms`. Pass this group to `ProbeGround(GroundObjects)`. Surfaces carrying SurfaceBonk belong to their own group: call `Action → SurfaceBonk.React(Character)` for them.

2. Quick start
--------------
At the start of the scene, call one action on the player object:
  Apply Snappy Preset  — tight, responsive feel;
  Apply Soft Preset    — soft and absorbent;
  Apply Cartoon Preset — pronounced cartoon squash-and-stretch.
It sets the numbers in the behaviors once.

3. Behaviors and their actions
------------------------------
Call format: `Action → Behavior.Function(parameters)`. The action targets the object carrying that behavior.

Toon — works on its own; optional `Action → Toon.Squash(Strength, Duration)`.
Jelly — at movement start `Action → Jelly.Kick(Strength)`; pause/resume: `Action → Jelly.Pause()`, `Action → Jelly.Resume()`.
AirLean — works on its own; optional `Action → AirLean.Pulse(Side, Strength, Duration)`.
GroundBrake — works on its own and yields to Wall Bonk.
IdleBreath — works on its own.
SurfaceBonk — put it on a wall or floor together with Tween; on impact `Action → SurfaceBonk.React(Character)`.
PopIn — create the object, then `Action → PopIn.ProbeGround(GroundObjects)`, where GroundObjects is the platform group from step 1. The object appears small, pops up and falls to the nearest ground.
Blink — `Action → Blink.StartBlink(Duration)`, `Action → Blink.StopBlink()`, `Action → Blink.SetBlinkOpacity(Opacity)`; states `IsBlinking`, `Blink time left`.
JuiceFX — works on its own; dust on demand `Action → JuiceFX.Burst(Count, Direction)`.
ScreenShake — `Action → ScreenShake.Shake(Duration)`, `Action → ScreenShake.Configure(AmplitudeArg)`, `Action → ScreenShake.ZoomPunch(Strength, Duration)`.
JuiceBusy — `Action → JuiceBusy.Claim(Duration)`, `Action → JuiceBusy.Release()`, `Action → JuiceBusy.PauseAll()`, `Action → JuiceBusy.ResumeAll()`.

4. Conditions and expressions
-----------------------------
- Is juice busy — true while the object is occupied by a GameFeel Kit effect.
- Juice time left — remaining seconds of the shared lock.
- Are juice effects paused — true while effects are paused.
All of them look for the JuiceBusy behavior on the given object.

5. Extension-level actions
--------------------------
The same calls are available directly on the object, without selecting a behavior:
- ToonSquash(Strength, Duration) — forced squash/stretch.
- JellyKick(Strength) — wobble on demand.
- AirLeanPulse(Side, Strength, Duration): Side -1 left, 1 right, 0 follows movement.
- DustBurst(Count, Direction): Direction -1 left, 1 right, 0 both directions.
- ZoomPunch(Strength, Duration) — short camera zoom impact.
- PauseAllJuice / ResumeAllJuice — pause and resume all effects.

Zero in a numeric argument means "use the value from the object property".

6. Zoom punch on landing
------------------------
ScreenShake has Zoom punch on hard landing (enabled by default), Zoom punch strength (0.06) and Zoom punch duration (0.18).
When Toon detects a hard landing, it triggers the shake and additionally a zoom punch.
