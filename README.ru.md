[English](README.md) · **Русский**

### Привет, я Дмитрий

Пишу инструменты и собираю железо. Инструменты для 1С, локальные утилиты, внеполосные консоли и домашний стек GPU/POWER9 под локальные LLM.

**Сейчас**

- [**volya**](https://github.com/DmNep/volya) — маленький кодирующий агент под Windows. Полная свобода, никаких ограничений: без песочницы, запретов и подтверждений. Один инструмент (`powershell`), только стандартная библиотека Python, Anthropic или любой локальный сервер с OpenAI-совместимым API.
- [**zyabra**](https://github.com/DmNep/zyabra) — локальный переключатель раскладки RU/EN. Ничего не сохраняет и не выходит в сеть. [Последний релиз](https://github.com/DmNep/zyabra/releases/latest).
- [**x_connector**](https://github.com/DmNep/x_connector) — внеполосная консоль Windows ↔ Linux по аудиокабелю. Команды в одну сторону, сетка VT100 обратно. Нужна, чтобы починить сеть на сервере, когда сети нет. Python, только stdlib. [Хабр](https://habr.com/ru/articles/1088862/)
- [**OpenSXM**](https://github.com/DmNep/OpenSXM) — открытая плата на пять бюджетных V100 SXM2, NVLink к соседней плате. Цепочка под большие локальные модели. Пока план и макеты.

**Локальные программы**

- [**zyrik**](https://github.com/DmNep/zyrik) — снимки экрана, которые никуда не утекают: без сети, на диск только по Ctrl+S, вставили — и снимок исчез. [Последний релиз](https://github.com/DmNep/zyrik/releases/latest)
- [**rdp_conn**](https://github.com/DmNep/rdp_conn) — канал RDP через буфер обмена. [Хабр](https://habr.com/ru/articles/1119124/)

**Железо и локальный ИИ**

- [**v100-hbm2-overclock**](https://github.com/DmNep/v100-hbm2-overclock) — разгон HBM2 на Tesla V100 (GV100): замеренные шаги, профили по картам
- [**ac922-2133-fix**](https://github.com/DmNep/ac922-2133-fix) — правка Hostboot для IBM AC922 / POWER9: родные 2133 MT/s памяти
- [**ac922-monitor**](https://github.com/DmNep/ac922-monitor) — веб-мониторинг AC922 (OpenBMC, блоки питания) и расхода жидкости (ESP32)
- [**llm-bench-1070**](https://github.com/DmNep/llm-bench-1070) / [**llm-bench-v100**](https://github.com/DmNep/llm-bench-v100) — скорость локальных LLM на GTX 1070 8 ГБ и Tesla V100 32 ГБ

**1С**

- [**1cPlantUML**](https://github.com/DmNep/1cPlantUML) — схема обменов между базами → PlantUML/PNG, без БСП. [Infostart](https://infostart.ru/1c/2109404/)
- [**1c-MSchem**](https://github.com/DmNep/1c-MSchem) — визуальная схема модуля 1С (процедуры и вызовы) через PlantUML
- [**1cTreeSchem**](https://github.com/DmNep/1cTreeSchem) — древовидная схема на PlantUML. [Infostart](https://infostart.ru/1c/2119093/)

**Клавиатуры и рабочий стол**

- [SofleChoc-Wireless](https://github.com/DmNep/SofleChoc-Wireless) / [zmk_SofleChoc-Wireless](https://github.com/DmNep/zmk_SofleChoc-Wireless) — раскладка ZMK для беспроводной Sofle Choc, F-ряд для отладки
- [komorebi](https://github.com/DmNep/komorebi) — мой конфиг тайлинга окон на Windows

**Интересы:** локальный ИИ · Rust · 1С · Keenetic · железо
