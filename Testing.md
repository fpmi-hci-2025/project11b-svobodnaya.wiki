# 🧪 Тестирование

[[← Назад на главную|Home]]

---

## 📊 Обзор

Проект включает комплексное тестирование всех компонентов:

| Компонент | Фреймворк | Кол-во тестов |
|-----------|-----------|---------------|
| Backend | pytest + pytest-asyncio | ~50 |
| Frontend | Vitest + Vue Test Utils | ~50 |
| Mobile | JUnit 4 | ~45 |

---

## 🐍 Backend Testing

### Настройка

Тесты используют SQLite in-memory базу для изоляции:

```python
# tests/conftest.py
TEST_DATABASE_URL = "sqlite+aiosqlite:///:memory:"
```

### Запуск тестов

```bash
cd project11b-backend-svobodnaya

# Все тесты
poetry run pytest tests/ -v

# Конкретный модуль
poetry run pytest tests/test_auth.py -v

# С покрытием
poetry run pytest tests/ -v --cov=app --cov-report=html

# Только быстрые тесты
poetry run pytest tests/ -v -m "not slow"
```

### Структура тестов

```
tests/
├── conftest.py           # Фикстуры и конфигурация
├── test_healthcheck.py   # Системные эндпоинты
├── test_auth.py          # Аутентификация
├── test_projects.py      # Проекты и участники
├── test_tasks.py         # Задачи
└── test_users.py         # Поиск пользователей
```

### Фикстуры

| Фикстура | Описание |
|----------|----------|
| `client` | AsyncClient для HTTP запросов |
| `db_session` | Сессия базы данных |
| `test_user` | Тестовый пользователь |
| `test_user2` | Второй тестовый пользователь |
| `auth_headers` | Заголовки авторизации |
| `test_project` | Тестовый проект |
| `test_task` | Тестовая задача |

### Пример теста

```python
@pytest.mark.asyncio
class TestLogin:
    async def test_login_success(self, client: AsyncClient, test_user):
        """Test successful login."""
        response = await client.post(
            "/api/auth/login",
            data={"username": "testuser", "password": "testpassword123"},
        )
        assert response.status_code == 200
        data = response.json()
        assert "access_token" in data
        assert data["token_type"] == "bearer"

    async def test_login_wrong_password(self, client: AsyncClient, test_user):
        """Test login with wrong password."""
        response = await client.post(
            "/api/auth/login",
            data={"username": "testuser", "password": "wrongpassword"},
        )
        assert response.status_code == 401
```

### Покрытие тестами

| Модуль | Покрытие |
|--------|----------|
| `auth.py` | Регистрация, логин, токены |
| `projects.py` | CRUD, участники, права доступа |
| `tasks.py` | CRUD, assignee, валидация |
| `users.py` | Поиск пользователей |

---

## 🌐 Frontend Testing

### Настройка

Используется Vitest с Vue Test Utils:

```javascript
// vite.config.js
export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true
  }
})
```

### Запуск тестов

```bash
cd project11b-web-svobodnaya

# Все тесты
npm test

# Watch mode
npm run test:watch

# С покрытием
npm run test:coverage
```

### Структура тестов

```
tests/
├── stores/
│   ├── auth.spec.js      # Auth store
│   ├── projects.spec.js  # Projects store
│   └── tasks.spec.js     # Tasks store
└── api/
    └── index.spec.js     # API клиент
```

### Мокирование API

```javascript
// Мок API модуля
vi.mock('../../src/api', () => ({
  authApi: {
    login: vi.fn(),
    register: vi.fn(),
    getMe: vi.fn()
  },
  setAuthToken: vi.fn()
}))

// Использование в тесте
import { authApi } from '../../src/api'

authApi.login.mockResolvedValue({
  data: { access_token: 'test-token' }
})
```

### Пример теста

```javascript
describe('Auth Store', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    vi.clearAllMocks()
  })

  it('should login successfully', async () => {
    const store = useAuthStore()
    authApi.login.mockResolvedValue({ data: { access_token: 'token' } })
    authApi.getMe.mockResolvedValue({ data: { id: 1, username: 'user' } })

    const result = await store.login('user', 'password')

    expect(result).toBe(true)
    expect(store.isAuthenticated).toBe(true)
  })
})
```

### Покрытие тестами

| Store | Тесты |
|-------|-------|
| `auth` | login, register, logout, state |
| `projects` | CRUD, members, loading/error |
| `tasks` | CRUD, tasksByStatus, clearTasks |

---

## 📱 Mobile Testing

### Настройка

Используется JUnit 4:

```kotlin
// build.gradle.kts
testImplementation(libs.junit)
```

### Запуск тестов

```bash
cd project11b-mobile-svobodnaya

# Unit тесты
./gradlew test

# Instrumented тесты
./gradlew connectedAndroidTest
```

### Структура тестов

```
app/src/test/java/com/example/huiban/
├── ModelsTest.kt          # Модели данных
├── AuthModelsTest.kt      # Auth модели
├── TaskRepositoryTest.kt  # Task repository
├── ProjectRepositoryTest.kt # Project repository
└── ValidationTest.kt      # Валидация
```

### Пример теста

```kotlin
class ModelsTest {
    @Test
    fun `TaskRequest should have default values`() {
        val request = TaskRequest(
            title = "Test Task",
            description = null,
            assigneeId = null
        )

        assertEquals("todo", request.status)
        assertEquals("medium", request.complexity)
    }

    @Test
    fun `TaskStatus enum should have correct values`() {
        assertEquals(4, TaskStatus.values().size)
        assertTrue(TaskStatus.values().contains(TaskStatus.TODO))
        assertTrue(TaskStatus.values().contains(TaskStatus.DONE))
    }
}
```

### Покрытие тестами

| Класс | Тесты |
|-------|-------|
| Models | Все data classes и enums |
| Validation | Username, password, project, task |
| Repository | Структура и defaults |

---

## 🔄 CI/CD Integration

### GitHub Actions

Тесты автоматически запускаются при:
- Push в `main` / `develop`
- Pull Request

```yaml
# Backend
- name: Run tests
  run: poetry run pytest tests/ -v

# Frontend
- name: Run tests
  run: npm test
```

### Pre-commit проверки

```bash
# Backend
poetry run black --check app/ tests/
poetry run pytest tests/ -v

# Frontend
npm run lint
npm test
```

---

## 📈 Best Practices

### Написание тестов

1. **Изоляция** — каждый тест независим
2. **Читаемость** — понятные названия тестов
3. **AAA паттерн** — Arrange, Act, Assert
4. **Мокирование** — изолировать внешние зависимости

### Именование

```python
# Python
def test_login_success(self):
def test_login_wrong_password(self):
def test_register_duplicate_username(self):
```

```javascript
// JavaScript
it('should login successfully')
it('should handle login error')
it('should clear user data on logout')
```

```kotlin
// Kotlin
@Test
fun `TaskRequest should have default values`()
@Test
fun `username should not be empty`()
```

### Структура теста

```python
# 1. Arrange (подготовка)
user = create_test_user()

# 2. Act (действие)
response = await client.post("/api/auth/login", data=credentials)

# 3. Assert (проверка)
assert response.status_code == 200
assert "access_token" in response.json()
```

---

## 🐛 Debugging Tests

### Backend

```bash
# Подробный вывод
poetry run pytest tests/ -v --tb=long

# Остановка на первой ошибке
poetry run pytest tests/ -x

# Запуск конкретного теста
poetry run pytest tests/test_auth.py::TestLogin::test_login_success -v
```

### Frontend

```bash
# Debug mode
npm run test:watch

# Конкретный файл
npm test -- tests/stores/auth.spec.js
```

### Mobile

```bash
# Подробный вывод
./gradlew test --info

# Конкретный тест
./gradlew test --tests "com.example.huiban.ModelsTest"
```

---

[[← Назад на главную|Home]] | [[Разработка ←|Development]] | [[CI/CD →|CI-CD]]

