# 👨‍💻 Руководство разработчика

[[← Назад на главную|Home]]

---

## 🛠️ Настройка окружения

### Требования

| Инструмент | Версия | Назначение |
|------------|--------|------------|
| Python | 3.12+ | Backend |
| Poetry | 1.7+ | Python dependencies |
| Node.js | 20+ | Frontend |
| npm | 10+ | Frontend dependencies |
| Docker | 20.10+ | Контейнеризация |
| Android Studio | Hedgehog+ | Mobile |

---

## 🔧 Backend Development

### Установка

```bash
cd project11b-backend-svobodnaya

# Установка Poetry (если не установлен)
curl -sSL https://install.python-poetry.org | python3 -

# Установка зависимостей
poetry install

# Активация виртуального окружения
poetry shell
```

### Запуск для разработки

```bash
# Запуск PostgreSQL в Docker
docker run -d \
  --name taskflow-db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=taskflow \
  -p 5432:5432 \
  postgres:15-alpine

# Настройка переменных окружения
export DATABASE_URL="postgresql+asyncpg://postgres:postgres@localhost:5432/taskflow"
export SECRET_KEY="dev-secret-key-123"

# Запуск сервера с hot-reload
poetry run uvicorn app.main:app --reload --port 8000
```

### Структура кода

```
app/
├── main.py           # Точка входа, FastAPI app
├── config.py         # Pydantic Settings
├── database.py       # SQLAlchemy engine, session
├── models.py         # ORM модели
├── schemas.py        # Pydantic схемы
├── auth.py           # JWT, password hashing
└── routers/
    ├── auth.py       # /api/auth/*
    ├── projects.py   # /api/projects/*
    ├── tasks.py      # /api/projects/*/tasks/*
    └── users.py      # /api/users/*
```

### Форматирование кода

```bash
# Форматирование с Black
poetry run black app/ tests/

# Проверка линтером
poetry run flake8 app/ tests/

# Проверка типов
poetry run mypy app/
```

---

## 🌐 Frontend Development

### Установка

```bash
cd project11b-web-svobodnaya

# Установка зависимостей
npm install
```

### Запуск для разработки

```bash
# Dev сервер с hot-reload
npm run dev

# Приложение доступно на http://localhost:5173
```

### Проксирование API

В `vite.config.js` настроен прокси для API запросов:

```javascript
export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true
      }
    }
  }
})
```

### Структура кода

```
src/
├── api/
│   └── index.js        # Axios client, API methods
├── components/
│   └── AppHeader.vue   # Общие компоненты
├── views/
│   ├── LoginView.vue
│   ├── RegisterView.vue
│   ├── ProjectsView.vue
│   └── ProjectDetailView.vue
├── stores/
│   ├── auth.js         # Аутентификация
│   ├── projects.js     # Проекты
│   └── tasks.js        # Задачи
├── router/
│   └── index.js        # Vue Router config
├── assets/
│   └── style.css       # Глобальные стили
├── App.vue
└── main.js
```

### Команды

| Команда | Описание |
|---------|----------|
| `npm run dev` | Dev сервер |
| `npm run build` | Production сборка |
| `npm run preview` | Предпросмотр сборки |
| `npm test` | Запуск тестов |
| `npm run lint` | ESLint проверка |
| `npm run format` | Prettier форматирование |

---

## 📱 Mobile Development

### Настройка

1. Откройте `project11b-mobile-svobodnaya` в Android Studio
2. Дождитесь синхронизации Gradle
3. Настройте эмулятор или подключите устройство

### Конфигурация API

В `RetrofitClient.kt`:

```kotlin
// Для эмулятора
private const val BASE_URL = "http://10.0.2.2:8000/"

// Для физического устройства (замените на IP компьютера)
private const val BASE_URL = "http://192.168.1.100:8000/"
```

### Структура кода

```
app/src/main/java/com/example/huiban/
├── MainActivity.kt                 # Entry point
├── data/
│   ├── api/
│   │   ├── ApiService.kt          # Retrofit interface
│   │   └── RetrofitClient.kt      # HTTP client
│   ├── model/
│   │   └── Models.kt              # Data classes
│   └── repository/
│       ├── AuthRepository.kt
│       ├── ProjectRepository.kt
│       └── TaskRepository.kt
└── ui/
    ├── screens/
    │   ├── LoginScreen.kt
    │   ├── RegisterScreen.kt
    │   ├── ProjectsScreen.kt
    │   └── ProjectDetailScreen.kt
    └── theme/
        ├── Color.kt
        ├── Theme.kt
        └── Type.kt
```

### Сборка

```bash
# Debug APK
./gradlew assembleDebug

# Release APK (требуется signing)
./gradlew assembleRelease

# Запуск тестов
./gradlew test
```

---

## 🧪 Тестирование

### Backend Tests

```bash
cd project11b-backend-svobodnaya

# Все тесты
poetry run pytest tests/ -v

# Конкретный файл
poetry run pytest tests/test_auth.py -v

# С coverage
poetry run pytest tests/ -v --cov=app
```

**Структура тестов:**
- `conftest.py` — фикстуры, test database
- `test_healthcheck.py` — системные эндпоинты
- `test_auth.py` — аутентификация
- `test_projects.py` — проекты и участники
- `test_tasks.py` — задачи
- `test_users.py` — поиск пользователей

### Frontend Tests

```bash
cd project11b-web-svobodnaya

# Все тесты
npm test

# Watch mode
npm run test:watch
```

**Структура тестов:**
- `tests/stores/auth.spec.js`
- `tests/stores/projects.spec.js`
- `tests/stores/tasks.spec.js`
- `tests/api/index.spec.js`

### Mobile Tests

```bash
cd project11b-mobile-svobodnaya

# Unit тесты
./gradlew test

# Instrumented тесты
./gradlew connectedAndroidTest
```

---

## 🎨 Стилизация

### Цветовая схема

| Цвет | HEX | Использование |
|------|-----|---------------|
| Primary Orange | `#FF6B00` | Основной акцент |
| Light Orange | `#FF8C42` | Hover состояния |
| Dark Orange | `#E55B00` | Active состояния |
| Background Dark | `#1A1A2E` | Тёмный фон |
| Surface | `#16213E` | Карточки |

### CSS переменные (Frontend)

```css
:root {
  --color-primary: #FF6B00;
  --color-primary-light: #FF8C42;
  --color-primary-dark: #E55B00;
  --color-background: #1A1A2E;
  --color-surface: #16213E;
}
```

### Material 3 (Mobile)

```kotlin
// Color.kt
val Orange = Color(0xFFFF6B00)
val OrangeLight = Color(0xFFFF8C42)
val OrangeDark = Color(0xFFE55B00)
```

---

## 📝 Git Workflow

### Ветки

| Ветка | Назначение |
|-------|------------|
| `main` | Production-ready код |
| `develop` | Интеграционная ветка |
| `feature/*` | Новые функции |
| `bugfix/*` | Исправления багов |

### Commit Messages

```
feat: добавить функцию X
fix: исправить баг Y
docs: обновить документацию
refactor: рефакторинг Z
test: добавить тесты для W
```

### Pull Request

1. Создать feature branch от `develop`
2. Написать код и тесты
3. Проверить линтерами
4. Создать PR в `develop`
5. Code review
6. Merge

---

## 🚀 CI/CD

### GitHub Actions

При push/PR запускаются:

**Backend:**
1. Проверка форматирования (Black)
2. Unit тесты
3. Сборка Docker образа
4. Генерация OpenAPI spec

**Frontend:**
1. ESLint проверка
2. Prettier проверка
3. Unit тесты
4. Production сборка
5. Docker образ

### Локальная проверка перед push

```bash
# Backend
cd project11b-backend-svobodnaya
poetry run black --check app/ tests/
poetry run pytest tests/ -v

# Frontend
cd project11b-web-svobodnaya
npm run lint
npm test
npm run build
```

---

## 🐛 Debugging

### Backend

```python
# Добавить логирование
import logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)
logger.debug("Debug message")

# SQL запросы (в database.py)
engine = create_async_engine(settings.DATABASE_URL, echo=True)
```

### Frontend

```javascript
// Vue Devtools
// Установить расширение для Chrome/Firefox

// Логирование в store
console.log('State:', store.$state)
```

### Mobile

```kotlin
// Logcat
Log.d("TAG", "Debug message")

// Retrofit logging (уже настроено)
// OkHttpClient с HttpLoggingInterceptor
```

---

[[← Назад на главную|Home]] | [[API Reference ←|API-Reference]] | [[Тестирование →|Testing]]

