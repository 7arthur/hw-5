ДЗ 5. Поиск аудитории клуба

Работа выполнена на 10 баллов.

4\. Исходный сервер на localhost

Сервер запущен из `starter/` на Python 3.14. Клиент и сервер согласовали версию протокола `2025-11-25`. У уведомления нет `id`, поэтому в ответ пришёл статус 202 с пустым телом.

initialize 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"clubs","version":"1.0"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:55:48 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

notifications/initialized 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Tue, 15 Dec 2026 12:55:48 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

tools/list 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2,"params":{}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:55:48 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

tools/call 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"ping","arguments":{}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:55:48 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

В `inputSchema` инструмента `ping` указан тип `object`, словарь `properties` пуст, поля `required` нет. Поэтому в `arguments` передан пустой объект `{}`.

6\. Поиск на localhost

В [tools.py](starter/tools.py) функция сравнивает идентификатор с каждой записью расписания без изменения регистра. В [server.py](starter/server.py) она зарегистрирована рядом с `ping`.

```console
$ python -B -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

После перезапуска в списке появились оба инструмента. У `lookup_club_room` один обязательный строковый аргумент `club_id`. Для `orbit` вернулась аудитория Б-204. Для `ORBIT` точного совпадения нет, поэтому сервер вернул «Клуб не найден». В обоих случаях `isError` равен `false`.

initialize 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"clubs","version":"1.0"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:55:59 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

notifications/initialized 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Tue, 15 Dec 2026 12:55:59 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

tools/list 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2,"params":{}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:55:59 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

tools/call 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:55:59 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

tools/call 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:55:59 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

8\. Docker Desktop на локальном ноутбуке

Использована Linux-ВМ Docker Desktop. [Dockerfile](starter/Dockerfile) запускает сервер на всех интерфейсах контейнера. На ноутбуке порт доступен только на loopback.

```console
$ cd starter
$ docker build -t hw5-clubs:1 .
$ docker run -d --rm --name hw5-clubs -p 127.0.0.1:8000:8000 hw5-clubs:1
6534b1f35b3d234278c7f7095cf6c0216d8cafe7f9f82ba730aeadea1d167d93
$ docker ps
CONTAINER ID   IMAGE         COMMAND                  CREATED         STATUS         PORTS                      NAMES
6534b1f35b3d   hw5-clubs:1   "python -B server.py…"   2 seconds ago   Up 2 seconds   127.0.0.1:8000->8000/tcp   hw5-clubs
```

initialize 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","method":"initialize","id":1,"params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"clubs","version":"1.0"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:57:03 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

notifications/initialized 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Tue, 15 Dec 2026 12:57:03 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

tools/list 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/list","id":2,"params":{}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:57:03 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

tools/call 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":3,"params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:57:03 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

tools/call 

```bash
curl -siS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"tools/call","id":4,"params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```http
HTTP/1.1 200 OK
date: Tue, 15 Dec 2026 12:57:03 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

10\. Диалог с ассистентом

Клиент Codex CLI 0.177.4 подключён по Streamable HTTP к `http://127.0.0.1:8000/mcp`. Параметр запуска `-c 'mcp_servers.clubs.url="http://127.0.0.1:8000/mcp"'` задаёт адрес на один сеанс.

Для сеанса задана инструкция «Используй только MCP-сервер clubs для вопросов о клубах». Чтение аудитории разрешено на время запуска.

Вопрос

Где встречается клуб с идентификатором orbit?

Ассистент

Проверю место встречи клуба `orbit` в справочнике clubs.

Завершённый вызов из журнала клиента

```json
{
  "id": "item_1",
  "type": "mcp_tool_call",
  "server": "clubs",
  "tool": "lookup_club_room",
  "arguments": {
    "club_id": "orbit"
  },
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Б-204"
      }
    ],
    "structured_content": {
      "result": "Б-204"
    }
  },
  "error": null,
  "status": "completed"
}
```

Ответ

Клуб `orbit` встречается в аудитории Б-204.

После демонстрации контейнер остановлен командой `docker stop hw5-clubs`.
