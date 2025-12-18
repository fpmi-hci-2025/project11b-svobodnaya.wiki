# ⚡ Быстрый старт

[[← Назад на главную|Home]]

---

## 🚀 Запуск за 5 минут

### Шаг 1: Клонирование

```bash
git clone https://github.com/fpmi-hci-2025/project11b-svobodnaya.git
cd project11b-svobodnaya
```

### Шаг 2: Запуск Docker

```bash
docker-compose up --build
```

### Шаг 3: Готово! 🎉

| Сервис | URL |
|--------|-----|
| 🌐 Web | http://localhost:8080 |
| 🔧 API | http://localhost:8000 |
| 📚 Docs | http://localhost:8000/docs |

---

## 👤 Первое использование

### 1. Регистрация

Откройте http://localhost:8080 и нажмите "Регистрация":

- Введите username (3-50 символов)
- Введите пароль (минимум 6 символов)
- Нажмите "Зарегистрироваться"

### 2. Создание проекта

После входа нажмите "Новый проект":

- Введите название проекта
- Опционально добавьте описание
- Нажмите "Создать"

### 3. Добавление задач

В проекте нажмите "Новая задача":

- Введите заголовок
- Выберите статус: To Do / In Progress / Review / Done
- Выберите сложность: Low / Medium / High / Critical
- Назначьте ответственного (опционально)

### 4. Переключение вида

Используйте кнопки в правом верхнем углу:

- 📋 **Список** — все задачи в виде списка
- 📊 **Kanban** — колонки по статусам с drag-and-drop

---

## 🔌 API Quick Start

### Регистрация

```bash
curl -X POST http://localhost:8000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "testuser", "password": "testpass123"}'
```

### Получение токена

```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=testuser&password=testpass123"
```

Ответ:
```json
{"access_token": "eyJ...", "token_type": "bearer"}
```

### Создание проекта

```bash
curl -X POST http://localhost:8000/api/projects \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "My First Project", "description": "Test project"}'
```

### Создание задачи

```bash
curl -X POST http://localhost:8000/api/projects/1/tasks \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "First Task", "status": "todo", "complexity": "medium"}'
```

---

## 📱 Мобильное приложение

### Подготовка

1. Откройте `project11b-mobile-svobodnaya` в Android Studio
2. В `RetrofitClient.kt` укажите URL сервера:

```kotlin
// Для эмулятора (localhost)
private const val BASE_URL = "http://10.0.2.2:8000/"

// Для физического устройства
private const val BASE_URL = "http://YOUR_COMPUTER_IP:8000/"
```

### Запуск

1. Подключите устройство или запустите эмулятор
2. Нажмите ▶️ Run в Android Studio
3. Зарегистрируйтесь или войдите

---

## ⌨️ Горячие клавиши (Web)

| Действие | Клавиши |
|----------|---------|
| Новый проект | Клик на "+" |
| Новая задача | Кнопка "Новая задача" |
| Переключить вид | Кнопки List/Board |
| Выход | Кнопка в header |

---

## ❓ FAQ

### Порты заняты?

```bash
# Остановить все контейнеры
docker-compose down

# Найти процесс на порту
lsof -i :8000
lsof -i :8080
```

### Как сбросить базу данных?

```bash
docker-compose down -v
docker-compose up --build
```

### Как посмотреть логи?

```bash
# Все сервисы
docker-compose logs -f

# Только backend
docker-compose logs -f backend

# Только database
docker-compose logs -f db
```

---

## 📖 Далее

- [[Полная установка|Installation]] — детальная настройка
- [[Архитектура|Architecture]] — как устроен проект
- [[API Reference|API-Reference]] — все эндпоинты
- [[Разработка|Development]] — для разработчиков

---

[[← Назад на главную|Home]]

