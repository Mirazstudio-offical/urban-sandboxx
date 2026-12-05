# Flatbody Dedicated Server (Plain JS)

Автоматически собран из `src/aiTraffic.ts`, `src/pedestrianSystem.ts`, `src/physics.ts`, `src/trainSystem.ts` и `src/loadMap.ts`.
Внешние npm-зависимости не требуются — всё собрано в один файл `server.mjs`.

## Запуск
```bash
node server.mjs
```

## Параметры (CLI или переменные окружения)
- `PORT=3001` (`--port=3001`)
- `HOST=0.0.0.0` (`--host=0.0.0.0`)
- `ROOM_CODE=dedicated` (`--room=dedicated`)
- `SERVER_NAME="Мой сервер"` (`--name=...`)
- `GAME_MODE=freeroam` (`career` | `freeroam`, `--mode=freeroam`)
- `MAX_PLAYERS=16` (`--maxPlayers=16`)
- `TRAFFIC_ENABLED=true` (`--traffic=on|off`)
- `VEHICLE_COUNT=15` (`--vehicles=15`)
- `PEDESTRIAN_COUNT=10` (`--peds=10`)
- `PASSWORD_REQUIRED=false` (`--password=true`)
- `TICK_HZ=20` / `SYNC_HZ=8`
- `DATA_DIR=./server-data`

Подключение из игры: во вкладке «Онлайн → По коду» или главном меню введите `ws://IP:3001` (или `wss://домен`).
