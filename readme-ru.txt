JellyMotion — guide / гайд по использованию
===========================================

Английская версия: [README.md](README.md)

JellyMotion — процедурный набор game feel-эффектов для платформеров в GDevelop.
Версия 1.7.0. Не требует спрайтов, Particle Emitter, картинок и звуков: всё рисуется и считается самим расширением.

1. Подключение
--------------
- Откройте проект в GDevelop.
- Подключите расширение JellyMotion к проекту. Экспортируется только расширение, демо-сцена в поставку не входит.
- Установите расширение Camera shake (CameraShake) из магазина расширений GDevelop. Оно нужно для ScreenShake, жёстких приземлений Toon и ReduceMotion.
- На объекте игрока включите стандартные поведения PlatformerObject и Tween.
- Добавьте на того же игрока поведения JellyMotion: Toon, Jelly, AirLean, GroundBrake, IdleBreath, JuiceFX, ScreenShake и JuiceBusy.
- Если нужен режим уменьшенного движения, добавьте на игрока ReduceMotion.
- В инспекторе у параметров Tween / PlatformerObject укажите имена реальных поведений объекта.
- Соберите все пассивные поверхности, по которым игрок ходит и на которые приземляется, в одну группу объектов, например `Platforms`. Эту группу передавайте в `ProbeGround(GroundObjects)`. Поверхности с поведением SurfaceBonk оставьте отдельной группой: для них вызывайте `Action → SurfaceBonk.React(Character)`.

2. Быстрый старт
----------------
В начале сцены вызовите одно действие на объекте игрока:
  Apply Snappy Preset  — резкий, собранный отклик;
  Apply Soft Preset    — мягкий, амортизирующий;
  Apply Cartoon Preset — заметный мультяшный squash-and-stretch.
Оно один раз расставляет числа в поведениях.

3. Поведения и их действия
--------------------------
Формат вызова: `Action → Behavior.Function(параметры)`. Действие применяется к объекту с этим поведением.

Toon — работает само; при желании `Action → Toon.Squash(Strength, Duration)`.
Jelly — в начале движения `Action → Jelly.Kick(Strength)`; пауза и продолжение: `Action → Jelly.Pause()`, `Action → Jelly.Resume()`.
AirLean — работает само; при желании `Action → AirLean.Pulse(Side, Strength, Duration)`.
GroundBrake — работает само, уступает Wall Bonk.
IdleBreath — работает само.
SurfaceBonk — повесьте на стену или пол вместе с Tween; при ударе `Action → SurfaceBonk.React(Character)`.
PopIn — создайте объект, затем `Action → PopIn.ProbeGround(GroundObjects)`, где GroundObjects — группа платформ из пункта 1. Объект появится маленьким, вскочит и упадёт на ближайшую землю.
Blink — `Action → Blink.StartBlink(Duration)`, `Action → Blink.StopBlink()`, `Action → Blink.SetBlinkOpacity(Opacity)`; состояния `IsBlinking`, `Blink time left`.
JuiceFX — работает само; пыль по требованию `Action → JuiceFX.Burst(Count, Direction)`.
ScreenShake — `Action → ScreenShake.Shake(Duration)`, `Action → ScreenShake.Configure(AmplitudeArg)`, `Action → ScreenShake.ZoomPunch(Strength, Duration)`.
JuiceBusy — `Action → JuiceBusy.Claim(Duration)`, `Action → JuiceBusy.Release()`, `Action → JuiceBusy.PauseAll()`, `Action → JuiceBusy.ResumeAll()`.
ReduceMotion — `Action → ReduceMotion.Enable()`, `Action → ReduceMotion.Disable()`, `Action → ReduceMotion.SetStrength(Strength)`; состояния `IsReducedMotion`, `MotionScale`.

4. Условия и выражения
----------------------
- Is juice busy — true, пока объект занят эффектом JellyMotion.
- Juice time left — сколько секунд ещё держится блокировка.
- Are juice effects paused — true, пока эффекты на паузе.
- Is reduced motion — true, пока уменьшенное движение включено.
- Motion scale — текущий множитель движения: 1 — полное движение, 0 — без движения.
Проверки JuiceBusy ищут поведение JuiceBusy на переданном объекте. Проверки ReduceMotion ищут ReduceMotion.

5. Ручные действия уровня расширения
------------------------------------
Те же вызовы доступны сразу на объекте, без выбора поведения:
- ToonSquash(Strength, Duration) — принудительный squash/stretch.
- JellyKick(Strength) — дрожание по требованию.
- AirLeanPulse(Side, Strength, Duration): Side -1 влево, 1 вправо, 0 по движению.
- DustBurst(Count, Direction): Direction -1 влево, 1 вправо, 0 в обе стороны.
- ZoomPunch(Strength, Duration) — удар зумом камеры.
- PauseAllJuice / ResumeAllJuice — пауза и продолжение всех эффектов.

Ноль в числовом аргументе означает «взять значение из свойства объекта».

6. Zoom punch на приземлении
----------------------------
У ScreenShake есть Zoom punch on hard landing (включено по умолчанию), Zoom punch strength (0.06) и Zoom punch duration (0.18).
Когда Toon ловит жёсткое приземление, он вызывает shake и дополнительно zoom punch.

7. Уменьшенное движение
-----------------------
ReduceMotion — это настройка доступности, которая из одного места уменьшает все эффекты JellyMotion: squash и stretch, jelly, air lean, ground brake, idle breath, pop-in, пыль, тряску камеры и zoom punch.

- `Enabled` — включать уменьшенное движение при старте сцены. По умолчанию выключено.
- `Strength` — доля сохраняемого движения, пока режим включён. 0 — убрать движение, 1 — оставить полное. По умолчанию 0.25.
- `Action → ReduceMotion.Enable()` — включить уменьшенное движение с заданным Strength.
- `Action → ReduceMotion.Disable()` — выключить режим и вернуть полное движение.
- `Action → ReduceMotion.SetStrength(Strength)` — изменить Strength во время игры. Если режим включён, новое значение применяется сразу.
- `IsReducedMotion` — true, пока уменьшенное движение включено.
- `MotionScale` — текущий множитель движения: 1 — полное движение, 0 — без движения.

Состояние хранится в переменных объекта:
- `JM_ReduceEnabled` — 1, пока режим включён, иначе 0.
- `JM_ReduceAmount` — доля убранного движения: 0 — полное движение, 1 — без движения. Если переменной нет, она считается равной 0.
- `JM_ReduceStrength` — текущее значение Strength.
- `JM_ShakeAmplitude` — базовая амплитуда тряски камеры, сохранённая при старте поведения.

Свойства задаются в инспекторе, действия вызываются из событий. Дополнительные объекты, спрайты и ассеты не нужны.
