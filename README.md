# XER Runner v1.0

**Русский** | [English](#english)

Автономный браузерный 2D-платформер, который превращает любой календарно-сетевой график **Oracle Primavera P6 (`.xer`)** в игровой уровень. Работает из одного файла `index.html` без сервера, интернета и внешних библиотек.

![Главный экран XER Runner](screenshot.png)

---

## Русский

### Возможности
- **Парсер `.xer` (Primavera P6):** автоопределение кодировки (`UTF-8` / `Windows-1251`), разбор `PROJECT`, `PROJWBS`, `TASK`, `TASKPRED`, критического пути по `driving_path_flag`, вех (`TT_Mile`, `TT_FinMile`), фактического прогресса (`phys_complete_pct`) и жёстких ограничений. Встроен демо-график на 36 работ.
- **4 игровых этажа и пачки `[×N]`:** критический путь (1-й этаж), малый резерв (2-й), параллельные СМР/ПИР (3-й), вехи и бонусный путь (4-й). Работы в один день на одном этаже схлопываются в пачку `[×N]`, а пустые календарные паузы сжимаются.
- **Вехи-звёздочки:** жёлтая звезда (обычная веха) даёт `+100` к премии, чёрная звезда (веха с жёстким ограничением) забирает `-100`.
- **Иерархия WBS в геймплее:** первые 4 уровня WBS меняют фон и силуэты стройплощадки, на границах WBS ставятся чекпоинты, а закрытие раздела WBS на 100% даёт бонус **`+30%`**.
- **Надвигающийся `Data Date`:** настраиваемая скорость (`0.5x–2.5x`), пресеты (*Спокойно / Норма / Дедлайн / Аврал*) и автозамедление на пиковых участках. 3 жизни (каски), финишный флагшток «АКТ СДАЧИ» и «Расчётный лист премии».
- **6 персонажей с перками:** Джун М/Ж (`+15%` бег), Мидл М/Ж (`+20%` премия), Сеньор М/Ж (`-15%` скорости `Data Date`, прочные опоры).
- **Настройки (кнопка шестерёнки):** две темы (*Денди / 8-бит* и *Чертёж / P6*), переключение языка (*Русский / English*), 10 валют как в Primavera, звук (Web Audio API) и фильтры уровня (*скрыть завершённые работы*, *скрыть некритический путь*).
- **Менеджер проектов (в стиле P6):** хранение распарсенных графиков и сохранений в `IndexedDB` (с fallback на `localStorage`).

### Управление
- `A` / `D` или `←` / `→` — бег
- `W` / `↑` / `Space` — прыжок
- `Ctrl + E` — спрыг на этаж ниже
- `Esc` / `P` — пауза и настройка темпа `Data Date`

### Запуск
Просто откройте [`index.html`](index.html) двойным кликом в любом современном браузере.

### Автор и лицензия
**Автор:** А. Кодак (`alekkodak@gmail.com`)  
**Лицензия:** некоммерческая лицензия — см. [`LICENSE`](LICENSE). Копирование, распространение и коммерческое использование без письменного разрешения автора запрещены.

---

## English

A portable, single-file browser 2D platformer that turns any **Oracle Primavera P6 (`.xer`)** schedule into a playable level. Runs directly from `index.html` with zero servers, internet, or external libraries.

### Features
- **Primavera P6 `.xer` Parser:** automatic `UTF-8` / `Windows-1251` decoding; parses `PROJECT`, `PROJWBS`, `TASK`, and `TASKPRED`, critical path via `driving_path_flag`, milestones (`TT_Mile`, `TT_FinMile`), physical % complete (`phys_complete_pct`), and hard constraints. Includes a built-in 36-task demo schedule.
- **4 Fixed Floors & `[×N]` Batches:** Critical path (Floor 1), low float (Floor 2), parallel work (Floor 3), and milestones/bonus path (Floor 4). Same-day tasks on the same floor group into `[×N]` batch blocks, and long empty calendar gaps are automatically folded.
- **Star Milestones:** yellow stars grant `+100` bonus on touch; black stars (hard-constrained milestones) deduct `-100`.
- **WBS-Driven Gameplay:** the first 4 WBS levels dynamically shape the background palette, silhouettes, midground structures, and atmospheric details; checkpoints are placed at WBS boundaries; closing 100% of a WBS section awards a **`+30%`** bonus.
- **Advancing `Data Date`:** configurable pace (`0.5x–2.5x`), quick presets (*Calm / Normal / Deadline / Crunch*), and automatic peak slowdown. 3 lives (hardhats), `HANDOVER` flagpole, and final Bonus Payslip.
- **6 Characters with Perks:** Junior M/F (`+15%` run speed), Middle M/F (`+20%` bonus), Senior M/F (`-15%` `Data Date` speed & stronger fragile platforms).
- **Game Settings (gear icon):** 2 themes (*8-bit / Retro* and *Blueprint / P6*), RU/EN language switcher, 10 Primavera-style currencies, synthesized Web Audio SFX, and level filters (*Hide completed tasks*, *Hide non-critical path*).
- **P6-Style Project Manager:** stores parsed schedules and checkpoint saves locally in `IndexedDB` (with `localStorage` fallback).

### Controls
- `A` / `D` or `←` / `→` — run
- `W` / `↑` / `Space` — jump
- `Ctrl + E` — drop down one floor
- `Esc` / `P` — pause & `Data Date` speed settings

### How to Run
Double-click [`index.html`](index.html) to open it in any modern browser.

### Author & License
**Author:** A. Kodak (`alekkodak@gmail.com`)  
**License:** Non-Commercial License — see [`LICENSE`](LICENSE). Copying, redistribution, or commercial use without prior written permission from the author is prohibited.
