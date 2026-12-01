GameFeel Kit — guide / гайд по использованию
============================================

GameFeel Kit (внутреннее имя: GameFeelKit) — процедурный набор game feel-эффектов для платформеров в GDevelop.
Версия 1.6.0. Не требует спрайтов, Particle Emitter, картинок и звуков: всё рисуется и считается самим расширением.

1. Подключение
--------------
- Откройте проект в GDevelop.
- Подключите расширение GameFeel Kit к проекту. Экспортируется только расширение, демо-сцена в поставку не входит.
- На объекте игрока включите стандартные поведения PlatformerObject и Tween.
- Добавьте на того же игрока поведения GameFeel Kit: Toon, Jelly, AirLean, GroundBrake, IdleBreath, JuiceFX, ScreenShake и JuiceBusy.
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

4. Условия и выражения
----------------------
- Is juice busy — true, пока объект занят эффектом GameFeel Kit.
- Juice time left — сколько секунд ещё держится блокировка.
- Are juice effects paused — true, пока эффекты на паузе.
Все ищут поведение JuiceBusy на переданном объекте.

5. Ручные действия уровня расширения
-------------------------------------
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
