# 🔐 JWT и Авторизация

В `client-worker` реализована авторизация через JWT с использованием `flask-jwt-extended`.

## 🔑 Процесс логина

1. Пользователь отправляет `POST /login` с логином/паролем
2. Сервер возвращает JWT токен
3. Все защищённые маршруты требуют заголовок:

```
Authorization: Bearer <токен>
```

## 🔐 Swagger UI

JWT авторизация встроена в OpenAPI:

```yaml
components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

И используется в эндпоинтах:

```yaml
security:
  - BearerAuth: []
```

## 🔒 Защищённые маршруты

- `GET /protected`
- Все операции с контактами, кейсами, звонками и т.д.
