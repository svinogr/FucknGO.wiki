# API
### Создайть новый сервер на заданном порту и заданой статичной директорией
### Параметры запроса:

`POST //api/server`
`Cache-Control: no-cache`
`Content-Type: application/json`

`{`
  `"port": "8082",`
  `"static_resource": "./ui/web2"`
`}`

### Пример ответа:

``HTTP/1.1 200 OK``
``Content-Type: application/json``
``Date: Tue, 16 Feb 2021 05:58:29 GMT``
``Content-Length: 95``

``{``
  ``"id": 1613455109,``
  ``"static_resource": "./ui/web2",``
  ``"port": "8082",``
  ``"address": "0.0.0.0",``
  ``"is_run": true``
``}``

Response code: 200 (OK); Time: 62ms; Content length: 95 bytes

### Получить все запущенные сервера 
### Параметры запроса:

`GET //api/server`
`Cache-Control: no-cache`
`Content-Type: application/json`

### Пример ответа:

`HTTP/1.1 200 OK`
`Content-Type: application/json`
`Date: Tue, 16 Feb 2021 05:59:39 GMT`
`Content-Length: 196`

`{`
  `"id": 1613454687,`
  `"static_resource": "./ui/web/static",`
  `"port": "8080",`
  `"address": "0.0.0.0",`
  `"is_run": true`
`}{`
  `"id": 1613455109,`
  `"static_resource": "./ui/web2",`
  `"port": "8082",`
  `"address": "0.0.0.0",`
  `"is_run": true`
`}`

`Response code: 200 (OK); Time: 66ms; Content length: 196 bytes`

### Удалить запущенный севрер на заданом порту 
### Параметры запроса:

`DELETE http://localhost:8080/api/server/1613455303`
`Cache-Control: no-cache`
`Content-Type: application/json`

`Пример ответа:`

`HTTP/1.1 200 OK`
`Content-Type: application/json`
`Date: Tue, 16 Feb 2021 06:01:56 GMT`
`Content-Length: 96`

`{`
  `"id": 1613455303,`
  `"static_resource": "./ui/web2",`
  `"port": "8082",`
  `"address": "0.0.0.0",`
  `"is_run": false`
`}`

