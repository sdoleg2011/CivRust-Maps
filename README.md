# CivRust — карты

Публичный репозиторий ровно для одного: раздавать `.map` игрокам.

Rust скачивает кастомную карту по `server.levelurl` **только по https** — сборка Unity
запрещает нешифрованные загрузки, и по `http://` сервер молча зависает на загрузке мира.
Приватный репозиторий тоже не подходит: и сервер, и клиенты ходят за файлом анонимно.

## Карты

| Файл | Где используется | Прямая ссылка |
|---|---|---|
| `MiniGames-Phase01-Lobby-v54.map` | инстанс HUB (`server/hub`, MINIGAMES SERVER), текущая с 13.12.2026: новая версия карты маппера (v54 Color) | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/MiniGames-Phase01-Lobby-v54.map` |
| `MiniGames-Phase01-Lobby-v41.map` | прежняя карта HUB (11.12.2026), не используется | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/MiniGames-Phase01-Lobby-v41.map` |
| `hub_v2.map` | прежняя карта HUB, не используется | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/hub_v2.map` |
| `SeaWars-Tidevault-v29.4-Team.map` | инстанс SEAWARS (`server/seawars`, турнир Sea Battle на 4 команды), финальная (28.11 вечер: коллайдеры в устьях грота, правки лобби и пьедестала) | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/SeaWars-Tidevault-v29.4-Team.map` |
| `SeaWars-Tidevault-v29.3b-Team.map` | инстанс SEAWARS (`server/seawars`, турнир Sea Battle на 4 команды), прежняя (v29.3, перевыгруженная маппером 28.11: сущности в списке префабов) | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/SeaWars-Tidevault-v29.3b-Team.map` |
| `SeaWars-Tidevault-v29.3-Team.map` | прежняя версия SEAWARS, не используется | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/SeaWars-Tidevault-v29.3-Team.map` |
| `SeaWars-Tidevault-v29.2-Team.map` | прежняя версия SEAWARS, не используется | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/SeaWars-Tidevault-v29.2-Team.map` |
| `SeaWars-Tidevault-v29-Team.map` | прежняя версия SEAWARS, не используется | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/SeaWars-Tidevault-v29-Team.map` |
| `SeaWars-Tidevault-v25-Team.map` | прежняя версия SEAWARS, не используется | `https://raw.githubusercontent.com/sdoleg2011/CivRust-Maps/main/SeaWars-Tidevault-v25-Team.map` |

## Правила

1. **Меняешь карту — меняй имя файла** (`hub_v3.map` и так далее) и правь `MAPURL`
   в `server/start-hub-custom.bat` (для SeaWars — `MAPFILE` и `MAPURL` в `server/start-seawars.bat`). Клиенты кэшируют карту по URL: со старым именем
   часть игроков останется на прежней карте и будет проваливаться сквозь мир.
2. Файл на GitHub обязан быть ровно тем, что лежит в `server/maps` — иначе сервер и
   игроки окажутся в разных мирах.
3. Репозиторий должен оставаться **публичным**.
