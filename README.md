JellyMotion — usage guide
=========================

Russian version: [readme-ru.txt](readme-ru.txt)

JellyMotion is a procedural game feel toolkit for platformers in GDevelop.
Version 1.7.0. No sprites, Particle Emitter, images or sounds are required: everything is drawn and computed by the extension itself.
--------

1. Setup
- Open your project in GDevelop.
- Install the JellyMotion extension into the project. Only the extension is exported; the demo scene is not part of the package.
- Install the Camera shake extension (CameraShake) from the GDevelop extension store. ScreenShake, Toon hard landings and ReduceMotion use it for camera shake.
- Enable the standard PlatformerObject and Tween behaviors on your player object.
- Add these JellyMotion behaviors to the same player: Toon, Jelly, AirLean, GroundBrake, IdleBreath, JuiceFX, ScreenShake and JuiceBusy.
- Add ReduceMotion to the player when you need an accessibility switch for reduced motion.
- In the inspector, set the Tween / PlatformerObject behavior parameters to the actual behavior names used on the object.
- Put all passive surfaces the player walks on and lands on into one object group, for example `Platforms`. Pass this group to `ProbeGround(GroundObjects)`. Surfaces carrying SurfaceBonk belong to their own group: call `Action → SurfaceBonk.React(Character)` for them.
--------------

2. Quick start
At the start of the scene, call one action on the player object:\
&nbsp;Apply Snappy Preset  — tight, responsive feel;\
&nbsp;Apply Soft Preset    — soft and absorbent;\
&nbsp;Apply Cartoon Preset — pronounced cartoon squash-and-stretch.\
It sets the numbers in the behaviors once.\
------------------------------

3. Behaviors and their actions
Call format: `Action → Behavior.Function(parameters)`. The action targets the object carrying that behavior.

Toon — works on its own; optional `Action → Toon.Squash(Strength, Duration)`.
- Jelly — at movement start `Action → Jelly.Kick(Strength)`; pause/resume: `Action → Jelly.Pause()`, `Action → Jelly.Resume()`.
- AirLean — works on its own; optional `Action → AirLean.Pulse(Side, Strength, Duration)`.
- GroundBrake — works on its own and yields to Wall Bonk.
- IdleBreath — works on its own.
- SurfaceBonk — put it on a wall or floor together with Tween; on impact `Action → SurfaceBonk.React(Character)`.
- PopIn — create the object, then `Action → PopIn.ProbeGround(GroundObjects)`, where GroundObjects is the platform group from step 1. The object appears small, pops up and falls to the nearest ground.
- Blink — `Action → Blink.StartBlink(Duration)`, `Action → Blink.StopBlink()`, `Action → Blink.SetBlinkOpacity(Opacity)`; states `IsBlinking`, `Blink time left`.
- JuiceFX — works on its own; dust on demand `Action → JuiceFX.Burst(Count, Direction)`.\
- ScreenShake — `Action → ScreenShake.Shake(Duration)`, `Action → ScreenShake.Configure(AmplitudeArg)`, `Action → ScreenShake.ZoomPunch(Strength, Duration)`.
- JuiceBusy — `Action → JuiceBusy.Claim(Duration)`, `Action → JuiceBusy.Release()`, `Action → JuiceBusy.PauseAll()`, `Action → JuiceBusy.ResumeAll()`.\
- ReduceMotion — `Action → ReduceMotion.Enable()`, `Action → ReduceMotion.Disable()`, `Action → ReduceMotion.SetStrength(Strength)`; states `IsReducedMotion`, `MotionScale`.
-----------------------------

4. Conditions and expressions
- Is juice busy — true while the object is occupied by a JellyMotion effect.
- Juice time left — remaining seconds of the shared lock.
- Are juice effects paused — true while effects are paused.
- Is reduced motion — true while ReduceMotion is active.
- Motion scale — current motion multiplier: 1 means full motion, 0 means no motion.
The JuiceBusy checks look for the JuiceBusy behavior on the given object. The ReduceMotion checks look for ReduceMotion.
--------------------------

5. Extension-level actions
The same calls are available directly on the object, without selecting a behavior:
- ToonSquash(Strength, Duration) — forced squash/stretch.
- JellyKick(Strength) — wobble on demand.
- AirLeanPulse(Side, Strength, Duration): Side -1 left, 1 right, 0 follows movement.
- DustBurst(Count, Direction): Direction -1 left, 1 right, 0 both directions.
- ZoomPunch(Strength, Duration) — short camera zoom impact.\
- PauseAllJuice / ResumeAllJuice — pause and resume all effects.

Zero in a numeric argument means "use the value from the object property".
------------------------

6. Zoom punch on landing
ScreenShake has Zoom punch on hard landing (enabled by default), Zoom punch strength (0.06) and Zoom punch duration (0.18).
When Toon detects a hard landing, it triggers the shake and additionally a zoom punch.
-----------------

7. Reduced motion
ReduceMotion is an accessibility control that scales down every JellyMotion effect from one place: squash and stretch, jelly, air lean, ground brake, idle breath, pop-in, dust, camera shake and zoom punch.

- `Enabled` — start the scene with reduced motion on. Default: off.
- `Strength` — fraction of motion kept while reduced motion is active. 0 removes motion, 1 keeps full motion. Default: 0.25.
- `Action → ReduceMotion.Enable()` — turn reduced motion on with the configured Strength.
- `Action → ReduceMotion.Disable()` — turn it off and restore full motion.
- `Action → ReduceMotion.SetStrength(Strength)` — change Strength at runtime. If reduced motion is active, the new value applies immediately.
- `IsReducedMotion` — true while reduced motion is active.
- `MotionScale` — current motion multiplier: 1 means full motion, 0 means no motion.

The behavior stores its state in object variables:
- `JM_ReduceEnabled` — 1 while reduced motion is on, 0 otherwise.
- `JM_ReduceAmount` — fraction of motion removed: 0 is full motion, 1 is no motion. A missing variable is treated as 0.
- `JM_ReduceStrength` — the current Strength value.
- `JM_ShakeAmplitude` — the base camera shake amplitude saved when the behavior starts.

Set the behavior properties in the inspector, or call the actions from events. No additional objects, sprites or assets are needed.
