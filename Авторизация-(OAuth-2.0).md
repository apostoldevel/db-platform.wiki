За авторизацию в системе отвечает [сервер авторизации](https://github.com/apostoldevel/module-AuthServer). Результатом успешной авторизации будет получение _маркера доступа (токена)_.

**Маркер доступа** необходим для получения [доступа к API](https://github.com/apostoldevel/db-platform/wiki/%D0%94%D0%BE%D1%81%D1%82%D1%83%D0%BF-%D0%BA-API).

Авторизация возможна несколькими способами один из них - авторизация с использованием [учётных данных пользователя](https://github.com/apostoldevel/module-AuthServer?tab=readme-ov-file#%D1%83%D1%87%D1%91%D1%82%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B2%D0%BB%D0%B0%D0%B4%D0%B5%D0%BB%D1%8C%D1%86%D0%B0-%D1%80%D0%B5%D1%81%D1%83%D1%80%D1%81%D0%B0) системы.

### Получение маркера доступа (токена)

Пример запроса:
* **http request:**
```http request
POST /oauth2/token HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded
Authorization: Basic Y2xpZW50X2lkOnNlY3JldF9pZAo=

grant_type=password&username=test&password=test_pass&scope=http%3A%2F%2Flocalhost:8080&access_type=offline
```
В ответе будет маркер доступа (`access_token`). Маркер доступа будет сохранён также и в Cookie.

Пример ответа:
```json
{"scope": "http://localhost:8080", "secret": "uIfRbDlz0HzW+A6x0HwvXMW1kkMl8TY/bJtxKIpSPVvX7U6+IgqpKVTKp3WlaTF2", "session": "6e70656f6a67077c20fdc4e0e7c59131f1089cd5", "expires_in": 3600, "token_type": "Bearer", "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[сокращенно для краткости]._9qVG2akzJLypSZzjzWV-kYKEw12NeSvtzrbChx9JV4", "refresh_token": "8BnCTdZx4RnHcmFKxomyP/H6DZWFDvnQGnkJxMcyiQy94hR1YLa7IR8XlSEGi4NnFrxN0roT"}
```

**ВНИМАНИЕ**: Маркер доступа выдается на час.

### Продление маркер доступа (токена):

Пример запроса:
* **http request:**
```http request
POST /oauth2/token HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded
Authorization: Basic Y2xpZW50X2lkOnNlY3JldF9pZAo=

refresh_token=8BnCTdZx4RnHcmFKxomyP%2FH6DZWFDvnQGnkJxMcyiQy94hR1YLa7IR8XlSEGi4NnFrxN0roT&grant_type=refresh_token
```
