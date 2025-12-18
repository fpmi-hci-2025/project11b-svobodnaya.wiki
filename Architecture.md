# 🏗️ Архитектура проекта

[[← Назад на главную|Home]]

---

## 📐 Общая архитектура

TaskFlow построен по принципу **клиент-серверной архитектуры** с RESTful API.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              КЛИЕНТЫ                                     │
│                                                                          │
│   ┌───────────────────┐              ┌───────────────────┐              │
│   │   🌐 Vue.js Web   │              │  📱 Android App   │              │
│   │                   │              │                   │              │
│   │   • SPA           │              │  • Kotlin         │              │
│   │   • Vue Router    │              │  • Compose        │              │
│   │   • Pinia Store   │              │  • MVVM           │              │
│   │   • Axios HTTP    │              │  • Retrofit       │              │
│   └─────────┬─────────┘              └─────────┬─────────┘              │
│             │                                  │                         │
└─────────────┼──────────────────────────────────┼─────────────────────────┘
              │         HTTP/REST + JWT          │
              │                                  │
              ▼                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           🔧 BACKEND API                                 │
│                                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                        FastAPI Application                       │   │
│   │                                                                  │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │   │
│   │   │   Routers   │  │   Schemas   │  │    Auth     │             │   │
│   │   │             │  │  (Pydantic) │  │   (JWT)     │             │   │
│   │   │ • auth      │  │             │  │             │             │   │
│   │   │ • projects  │  │ • Request   │  │ • Login     │             │   │
│   │   │ • tasks     │  │ • Response  │  │ • Register  │             │   │
│   │   │ • users     │  │ • Validate  │  │ • Token     │             │   │
│   │   └─────────────┘  └─────────────┘  └─────────────┘             │   │
│   │                                                                  │   │
│   │   ┌─────────────────────────────────────────────────────────┐   │   │
│   │   │                  SQLAlchemy ORM (Async)                  │   │   │
│   │   │                                                          │   │   │
│   │   │   Models: User, Project, ProjectMember, Task            │   │   │
│   │   └─────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└───────────────────────────────────┬──────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        🗄️ PostgreSQL Database                            │
│                                                                          │
│   ┌───────────┐  ┌───────────┐  ┌───────────────┐  ┌───────────┐       │
│   │   users   │  │  projects │  │project_members│  │   tasks   │       │
│   ├───────────┤  ├───────────┤  ├───────────────┤  ├───────────┤       │
│   │ id        │◄─┤ owner_id  │  │ project_id    │──┤ project_id│       │
│   │ username  │  │ name      │  │ user_id       │  │ creator_id│       │
│   │ password  │  │ description│ │ joined_at     │  │ assignee_id│      │
│   │ created_at│  │ created_at│  └───────────────┘  │ title     │       │
│   └───────────┘  └───────────┘                     │ status    │       │
│                                                     │ complexity│       │
│                                                     └───────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 📂 Структура проекта

```
project11b-svobodnaya/
│
├── 📄 docker-compose.yaml          # Оркестрация всех сервисов
├── 📄 README.md                    # Документация проекта
│
├── 📁 project11b-backend-svobodnaya/
│   ├── 📁 app/
│   │   ├── 📄 main.py              # Точка входа FastAPI
│   │   ├── 📄 config.py            # Настройки приложения
│   │   ├── 📄 database.py          # Подключение к БД
│   │   ├── 📄 models.py            # SQLAlchemy модели
│   │   ├── 📄 schemas.py           # Pydantic схемы
│   │   ├── 📄 auth.py              # Аутентификация
│   │   └── 📁 routers/             # API роуты
│   │       ├── 📄 auth.py
│   │       ├── 📄 projects.py
│   │       ├── 📄 tasks.py
│   │       └── 📄 users.py
│   ├── 📁 tests/                   # Unit тесты
│   ├── 📄 Dockerfile
│   └── 📄 pyproject.toml
│
├── 📁 project11b-web-svobodnaya/
│   ├── 📁 src/
│   │   ├── 📁 api/                 # HTTP клиент
│   │   ├── 📁 components/          # Vue компоненты
│   │   ├── 📁 views/               # Страницы
│   │   ├── 📁 stores/              # Pinia stores
│   │   ├── 📁 router/              # Vue Router
│   │   └── 📄 App.vue
│   ├── 📁 tests/                   # Unit тесты
│   ├── 📄 Dockerfile
│   └── 📄 package.json
│
└── 📁 project11b-mobile-svobodnaya/
    ├── 📁 app/src/main/java/com/example/huiban/
    │   ├── 📁 data/
    │   │   ├── 📁 api/             # Retrofit API
    │   │   ├── 📁 model/           # Data classes
    │   │   └── 📁 repository/      # Репозитории
    │   ├── 📁 ui/
    │   │   ├── 📁 screens/         # Composable экраны
    │   │   └── 📁 theme/           # Тема приложения
    │   └── 📄 MainActivity.kt
    └── 📄 build.gradle.kts
```

---

## 🔐 Аутентификация

### Поток авторизации

```
┌─────────┐                          ┌─────────┐                    ┌────────┐
│ Client  │                          │   API   │                    │   DB   │
└────┬────┘                          └────┬────┘                    └───┬────┘
     │                                    │                             │
     │  1. POST /api/auth/login           │                             │
     │  {username, password}              │                             │
     │───────────────────────────────────►│                             │
     │                                    │  2. SELECT user             │
     │                                    │────────────────────────────►│
     │                                    │                             │
     │                                    │  3. User data               │
     │                                    │◄────────────────────────────│
     │                                    │                             │
     │                                    │  4. Verify password (bcrypt)│
     │                                    │                             │
     │  5. {access_token, token_type}     │                             │
     │◄───────────────────────────────────│                             │
     │                                    │                             │
     │  6. GET /api/projects              │                             │
     │  Authorization: Bearer <token>     │                             │
     │───────────────────────────────────►│                             │
     │                                    │  7. Validate JWT            │
     │                                    │  8. Extract user_id         │
     │                                    │                             │
     │  9. Projects data                  │                             │
     │◄───────────────────────────────────│                             │
     │                                    │                             │
```

### JWT Token Structure

```json
{
  "sub": "1",           // User ID
  "exp": 1703980800     // Expiration timestamp
}
```

---

## 🗄️ Модели данных

### ER-диаграмма

```
┌─────────────────┐       ┌─────────────────┐
│      User       │       │     Project     │
├─────────────────┤       ├─────────────────┤
│ id (PK)         │◄──────│ owner_id (FK)   │
│ username        │       │ id (PK)         │
│ hashed_password │       │ name            │
│ created_at      │       │ description     │
└────────┬────────┘       │ created_at      │
         │                │ updated_at      │
         │                └────────┬────────┘
         │                         │
         │    ┌────────────────────┴─────────────────────┐
         │    │                                          │
         ▼    ▼                                          ▼
┌─────────────────────┐                      ┌───────────────────┐
│   ProjectMember     │                      │       Task        │
├─────────────────────┤                      ├───────────────────┤
│ id (PK)             │                      │ id (PK)           │
│ project_id (FK)     │                      │ project_id (FK)   │
│ user_id (FK)        │                      │ creator_id (FK)   │
│ joined_at           │                      │ assignee_id (FK)  │
└─────────────────────┘                      │ title             │
                                             │ description       │
                                             │ status            │
                                             │ complexity        │
                                             │ created_at        │
                                             │ updated_at        │
                                             └───────────────────┘
```

### Перечисления

**TaskStatus:**
| Значение | Описание |
|----------|----------|
| `todo` | К выполнению |
| `in_progress` | В работе |
| `review` | На проверке |
| `done` | Завершено |

**TaskComplexity:**
| Значение | Описание |
|----------|----------|
| `low` | Низкая |
| `medium` | Средняя |
| `high` | Высокая |
| `critical` | Критическая |

---

## 🔄 Потоки данных

### Создание задачи

```
1. Пользователь заполняет форму создания задачи
2. Frontend отправляет POST /api/projects/{id}/tasks
3. Backend:
   a. Проверяет JWT токен
   b. Проверяет доступ к проекту
   c. Валидирует данные (Pydantic)
   d. Проверяет assignee (если указан)
   e. Создаёт запись в БД
   f. Возвращает созданную задачу
4. Frontend обновляет локальное состояние (Pinia)
5. UI перерисовывается
```

---

## 🐳 Docker архитектура

```
┌─────────────────────────────────────────────────────────────┐
│                    Docker Compose Network                    │
│                      (taskflow-network)                      │
│                                                              │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐       │
│  │     db      │   │   backend   │   │  frontend   │       │
│  │  PostgreSQL │   │   FastAPI   │   │   Nginx     │       │
│  │   :5432     │◄──│   :8000     │◄──│   :80       │       │
│  └─────────────┘   └─────────────┘   └─────────────┘       │
│         │                                    │               │
│         ▼                                    ▼               │
│  ┌─────────────┐                    ┌─────────────┐         │
│  │   Volume    │                    │  Static     │         │
│  │postgres_data│                    │  Files      │         │
│  └─────────────┘                    └─────────────┘         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
         │                                    │
         ▼                                    ▼
    localhost:5432                      localhost:8080
                    localhost:8000
```

---

[[← Назад на главную|Home]] | [[API Reference →|API-Reference]]

