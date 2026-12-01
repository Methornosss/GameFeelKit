GameFeel Kit — guide / гайд по использованию
============================================

GameFeel Kit (внутреннее имя: GameFeelKit) — процедурный набор game feel-эффектов для платформеров в GDevelop.
Версия 1.6.0. Не требует спрайтов, Particle Emitter, картинок и звуков: всё рисуется и считается самим расширением.

1. Подключение
--------------
- Откройте проект в GDevelop.
- Подключите расширение GameFeel Kit (в демо-проекте оно уже встроено).
- На объекте игрока включите стандартные поведения PlatformerObject и Tween.
- Добавьте на того же игрока поведения GameFeel Kit: Toon, Jelly, AirLean, GroundBrake, IdleBreath, JuiceFX, ScreenShake и JuiceBusy.
- В инспекторе у параметров Tween / PlatformerObject укажите имена реальных поведений объекта.

2. Быстрый старт
----------------
В начале сцены вызовите одно действие на объекте игрока:
  Apply Snappy Preset  — резкий, собранный отклик;
  Apply Soft Preset    — мягкий, амортизирующий;
  Apply Cartoon Preset — заметный мультяшный squash-and-stretch.
Оно один раз расставляет числа в поведениях. Пресеты heavy / bouncy / minimal не сделаны намеренно: этих трёх достаточно.

3. Поведения
------------
Toon — прыжок/приземление, растяжение и сплющивание, wall bonk, тряска при жёстком приземлении.
Jelly — пружинистое дрожание при беге; вызывайте Kick при начале движения.
AirLean — наклон в воздухе по направлению движения; есть Pulse для ручного вызова.
GroundBrake — сплющивание и наклон при торможении; уступает Wall Bonk.
IdleBreath — едва заметное «дыхание» на месте.
SurfaceBonk — повесьте на стену/пол вместе с Tween и вызывайте React при ударе.
PopIn — объект появляется маленьким, вскакивает и падает на ближайшую землю; вызовите ProbeGround с группой земель.
Blink — StartBlink / StopBlink плюс состояния IsBlinking и Blink time left.
JuiceFX — процедурная тень (raycast) и пыль при прыжке, приземлении и шагах.
ScreenShake — Shake, Configure и Zoom punch; амплитуда и длительность настраиваются в инспекторе.
Shadow — старое поведение; в новых проектах используйте JuiceFX.
JuiceBusy — общий координатор: Claim / Release, PauseAll / ResumeAll и пресеты.

4. Условия и выражения
----------------------
- Is juice busy — true, пока объект занят эффектом GameFeel Kit.
- Juice time left — сколько секунд ещё держится блокировка.
- Are juice effects paused — true, пока эффекты на паузе.
Все ищут поведение JuiceBusy на переданном объекте.

5. Ручные действия
------------------
- Toon squash (Strength, Duration) — принудительный squash/stretch.
- Jelly kick (Strength) — дрожание по требованию.
- Air lean pulse (Side, Strength, Duration): Side -1 влево, 1 вправо, 0 по движению.
- Dust burst (Count, Direction): Direction -1 влево, 1 вправо, 0 в обе стороны.
- Zoom punch (Strength, Duration) — удар зумом камеры.
- Pause all juice / Resume all juice — пауза и продолжение всех эффектов.

Ноль в числовом аргументе означает «взять значение из свойства объекта».

6. Zoom punch на приземлении
----------------------------
У ScreenShake есть Zoom punch on hard landing (включено по умолчанию), Zoom punch strength (0.06) и Zoom punch duration (0.18).
Когда Toon ловит жёсткое приземление, он вызывает shake и дополнительно zoom punch. Выключите Zoom punch on hard landing, если нужен только shake.

7. Если вы из Unity
-------------------
Это аналог «juice» на C#, только без скриптов: состояние лежит в переменных объекта и поведениях, а запуск идёт из событий GDevelop. JuiceBusy работает как простой координатор, чтобы эффекты не перебивали друг друга.

8. Что пока не входит
---------------------
- Reduce motion — отложен до финального этапа.
- Пресеты heavy / bouncy / minimal — не добавлялись.
- Никаких новых объектов, спрайтов и Particle Emitter в расширении нет.
- Подписи самого расширения на английском; этот файл — русское пояснение.
