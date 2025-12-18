# 📚 API Reference

[[← Назад на главную|Home]]

---

## 🌐 Базовая информация

| Параметр | Значение |
|----------|----------|
| Base URL | `http://localhost:8000/api` |
| Формат | JSON |
| Аутентификация | Bearer Token (JWT) |
| Content-Type | `application/json` |

---

## 🔐 Аутентификация

Все защищённые эндпоинты требуют заголовок:

```http
Authorization: Bearer <access_token>
```

---

## 📋 Эндпоинты

### 🔑 Auth — Аутентификация

#### POST `/api/auth/register`

Регистрация нового пользователя.

**Требует аутентификации:** ❌

**Request Body:**
```json
{
  "username": "string (3-50 символов)",
  "password": "string (min 6 символов)"
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "username": "testuser",
  "created_at": "2024-01-15T10:30:00.000Z"
}
```

**Ошибки:**
| Код | Описание |
|-----|----------|
| 400 | Username already registered |
| 422 | Validation error |

---

#### POST `/api/auth/login`

Авторизация пользователя.

**Требует аутентификации:** ❌

**Content-Type:** `application/x-www-form-urlencoded`

**Request Body:**
```
username=testuser&password=mypassword
```

**Response:** `200 OK`
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

**Ошибки:**
| Код | Описание |
|-----|----------|
| 401 | Incorrect username or password |

---

#### GET `/api/auth/me`

Получение информации о текущем пользователе.

**Требует аутентификации:** ✅

**Response:** `200 OK`
```json
{
  "id": 1,
  "username": "testuser",
  "created_at": "2024-01-15T10:30:00.000Z"
}
```

---

### 📁 Projects — Проекты

#### GET `/api/projects`

Получение списка проектов пользователя.

**Требует аутентификации:** ✅

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "name": "My Project",
    "description": "Project description",
    "owner_id": 1,
    "owner": {
      "id": 1,
      "username": "testuser"
    },
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-01-15T10:30:00.000Z"
  }
]
```

---

#### POST `/api/projects`

Создание нового проекта.

**Требует аутентификации:** ✅

**Request Body:**
```json
{
  "name": "string (1-100 символов)",
  "description": "string | null"
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "name": "New Project",
  "description": "Description",
  "owner_id": 1,
  "owner": {
    "id": 1,
    "username": "testuser"
  },
  "members": [],
  "created_at": "2024-01-15T10:30:00.000Z",
  "updated_at": "2024-01-15T10:30:00.000Z"
}
```

---

#### GET `/api/projects/{project_id}`

Получение проекта по ID.

**Требует аутентификации:** ✅

**Path Parameters:**
| Параметр | Тип | Описание |
|----------|-----|----------|
| project_id | int | ID проекта |

**Response:** `200 OK`
```json
{
  "id": 1,
  "name": "My Project",
  "description": "Description",
  "owner_id": 1,
  "owner": {
    "id": 1,
    "username": "owner"
  },
  "members": [
    {
      "id": 1,
      "user": {
        "id": 2,
        "username": "member"
      },
      "joined_at": "2024-01-16T09:00:00.000Z"
    }
  ],
  "created_at": "2024-01-15T10:30:00.000Z",
  "updated_at": "2024-01-15T10:30:00.000Z"
}
```

**Ошибки:**
| Код | Описание |
|-----|----------|
| 403 | Access denied |
| 404 | Project not found |

---

#### PUT `/api/projects/{project_id}`

Обновление проекта (только владелец).

**Требует аутентификации:** ✅

**Request Body:**
```json
{
  "name": "string | null",
  "description": "string | null"
}
```

**Response:** `200 OK` — обновлённый проект

**Ошибки:**
| Код | Описание |
|-----|----------|
| 403 | Only owner can perform this action |
| 404 | Project not found |

---

#### DELETE `/api/projects/{project_id}`

Удаление проекта (только владелец).

**Требует аутентификации:** ✅

**Response:** `204 No Content`

---

### 👥 Project Members — Участники

#### POST `/api/projects/{project_id}/members`

Добавление участника в проект (только владелец).

**Требует аутентификации:** ✅

**Request Body:**
```json
{
  "user_id": 2
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "user": {
    "id": 2,
    "username": "newmember"
  },
  "joined_at": "2024-01-16T09:00:00.000Z"
}
```

**Ошибки:**
| Код | Описание |
|-----|----------|
| 400 | User is already a member |
| 400 | Owner cannot be added as member |
| 403 | Only owner can perform this action |
| 404 | User not found |

---

#### DELETE `/api/projects/{project_id}/members/{user_id}`

Удаление участника из проекта (только владелец).

**Требует аутентификации:** ✅

**Response:** `204 No Content`

> ⚠️ При удалении участника все его назначенные задачи становятся неназначенными.

---

#### GET `/api/projects/{project_id}/members`

Получение списка участников проекта.

**Требует аутентификации:** ✅

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "user": {
      "id": 2,
      "username": "member"
    },
    "joined_at": "2024-01-16T09:00:00.000Z"
  }
]
```

---

### ✅ Tasks — Задачи

#### GET `/api/projects/{project_id}/tasks`

Получение задач проекта.

**Требует аутентификации:** ✅

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "title": "Task Title",
    "description": "Task description",
    "status": "todo",
    "complexity": "medium",
    "project_id": 1,
    "creator_id": 1,
    "creator": {
      "id": 1,
      "username": "creator"
    },
    "assignee_id": 2,
    "assignee": {
      "id": 2,
      "username": "assignee"
    },
    "created_at": "2024-01-15T10:30:00.000Z",
    "updated_at": "2024-01-15T10:30:00.000Z"
  }
]
```

---

#### POST `/api/projects/{project_id}/tasks`

Создание задачи в проекте.

**Требует аутентификации:** ✅

**Request Body:**
```json
{
  "title": "string (1-200 символов)",
  "description": "string | null",
  "status": "todo | in_progress | review | done",
  "complexity": "low | medium | high | critical",
  "assignee_id": "int | null"
}
```

**Response:** `201 Created` — созданная задача

**Ошибки:**
| Код | Описание |
|-----|----------|
| 400 | Assignee must be project owner or member |
| 403 | Access denied |
| 404 | Project not found |

---

#### GET `/api/projects/{project_id}/tasks/{task_id}`

Получение задачи по ID.

**Требует аутентификации:** ✅

**Response:** `200 OK` — объект задачи

---

#### PUT `/api/projects/{project_id}/tasks/{task_id}`

Обновление задачи.

**Требует аутентификации:** ✅

**Request Body:**
```json
{
  "title": "string | null",
  "description": "string | null",
  "status": "todo | in_progress | review | done | null",
  "complexity": "low | medium | high | critical | null",
  "assignee_id": "int | null"
}
```

**Response:** `200 OK` — обновлённая задача

---

#### DELETE `/api/projects/{project_id}/tasks/{task_id}`

Удаление задачи.

**Требует аутентификации:** ✅

**Response:** `204 No Content`

---

### 👤 Users — Пользователи

#### GET `/api/users/search`

Поиск пользователей по username.

**Требует аутентификации:** ✅

**Query Parameters:**
| Параметр | Тип | Описание |
|----------|-----|----------|
| q | string | Поисковый запрос (min 1 символ) |

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "username": "testuser"
  },
  {
    "id": 2,
    "username": "testuser2"
  }
]
```

---

### 🏥 System — Системные

#### GET `/healthcheck`

Проверка работоспособности API.

**Требует аутентификации:** ❌

**Response:** `200 OK`
```json
{
  "status": "healthy",
  "service": "taskflow-api"
}
```

---

#### GET `/`

Информация об API.

**Требует аутентификации:** ❌

**Response:** `200 OK`
```json
{
  "message": "TaskFlow API",
  "docs": "/docs"
}
```

---

## 📊 Схемы данных

### TaskStatus (enum)

| Значение | Описание |
|----------|----------|
| `todo` | К выполнению |
| `in_progress` | В работе |
| `review` | На проверке |
| `done` | Завершено |

### TaskComplexity (enum)

| Значение | Описание |
|----------|----------|
| `low` | Низкая сложность |
| `medium` | Средняя сложность |
| `high` | Высокая сложность |
| `critical` | Критическая сложность |

---

## ⚠️ Коды ошибок

| HTTP код | Описание |
|----------|----------|
| 200 | Успешный запрос |
| 201 | Ресурс создан |
| 204 | Успешное удаление |
| 400 | Неверный запрос |
| 401 | Не авторизован |
| 403 | Доступ запрещён |
| 404 | Ресурс не найден |
| 422 | Ошибка валидации |
| 500 | Внутренняя ошибка сервера |

### Формат ошибки

```json
{
  "detail": "Error message"
}
```

---

## 🔗 Swagger UI

Интерактивная документация доступна по адресу:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc
- **OpenAPI JSON:** http://localhost:8000/openapi.json

---

[[← Назад на главную|Home]] | [[Архитектура ←|Architecture]] | [[Разработка →|Development]]

