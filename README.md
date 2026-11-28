# OpenArena — Quake III Arena в браузере

Полная **OpenArena** (свободная замена Quake III Arena) запускается прямо в браузере:
движок ioquake3 1.36 скомпилирован в WebAssembly, рендер — WebGL2,
звук — WebAudio. Ничего не устанавливается: игра целиком работает на устройстве пользователя.

**Играть:** https://enterpc-core.github.io/openarena-web/

## Что внутри

| Слой | Что это | Лицензия |
|---|---|---|
| Движок | ioquake3 `1.36_g58839361`, сборка `emscripten-wasm32` | GPLv2 |
| Игровые данные | OpenArena 0.8.8 (`baseoa/*.pk3`, ~380 МБ) | CC BY-SA 3.0 |
| Страница | лендинг + полноэкранный плеер | — |

Боты, deathmatch / team deathmatch / tournament, все арены, тач-управление на телефоне
(стик, FIRE, JUMP, WPN). Сетевой игры нет: сборка запускается с `net_enabled 0`, матчи идут локально.

## Как это работает

1. `index.html` — лендинг, по кнопке «Играть» открывает `ioquake3.html` в полноэкранном фрейме.
2. `ioquake3.html` читает `ioquake3-config.json`, скачивает перечисленные `.pk3` и монтирует их
   в виртуальную ФС Emscripten (`/baseoa`).
3. Движок стартует с `+set com_basegame baseoa +set fs_game baseoa` и грузит `vm/ui.qvm` из pak-файлов.

Первый запуск скачивает ~380 МБ, дальше браузер отдаёт их из кэша.

## Локальный запуск

```shell
python3 -m http.server 8080
# открыть http://127.0.0.1:8080/
```

Открывать через `file://` нельзя — WebAssembly и fetch требуют HTTP.

## Качество

- Рендер идёт в разрешении устройства (devicePixelRatio, до 2×), а не в CSS-пикселях — картинка резкая на телефонах.
- По умолчанию: `r_picmip 0`, анизотропная фильтрация, `r_subdivisions 1`, тени, MSAA-контекст WebGL.
- Кнопка **FAST** в плеере переключает режим экономии (`?q=fast`: 1×, `r_picmip 2`, без теней и сглаживания).

## Лицензии и атрибуция

- **ioquake3** — GPLv2, © id Software / ioquake3 contributors.
- **OpenArena** — данные CC BY-SA 3.0, © id Software / OpenArena Team.
- Тексты лицензий движка и игры лежат внутри pak-файлов (`COPYING`, `CREDITS`).

Quake III Arena — торговая марка id Software. Здесь используются только свободные данные OpenArena;
файлы коммерческой игры в репозитории отсутствуют.
