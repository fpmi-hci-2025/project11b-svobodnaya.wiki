# 📦 Установка и настройка

[[← Назад на главную|Home]]

---

## 📋 Требования

### Минимальные требования

| Компонент | Версия |
|-----------|--------|
| Docker | 20.10+ |
| Docker Compose | 2.0+ |
| Git | 2.30+ |

### Для локальной разработки

| Компонент | Версия | Назначение |
|-----------|--------|------------|
| Python | 3.12+ | Backend |
| Poetry | 1.7+ | Python dependencies |
| Node.js | 20+ | Frontend |
| npm | 10+ | Frontend dependencies |
| Android Studio | Hedgehog+ | Mobile |

---

## 🐳 Установка с Docker (рекомендуется)

### Шаг 1: Клонирование репозитория

```bash
git clone https://github.com/fpmi-hci-2025/project11b-svobodnaya.git
cd project11b-svobodnaya
```

### Шаг 2: Запуск всех сервисов

```bash
docker-compose up --build
```

### Шаг 3: Проверка работоспособности

После запуска проверьте доступность сервисов:

```bash
# Проверка API
curl http://localhost:8000/healthcheck

# Ожидаемый ответ:
# {"status": "healthy", "service": "taskflow-api"}
```

### 📍 Доступ к сервисам

| Сервис | URL |
|--------|-----|
| 🌐 Web приложение | http://localhost:8080 |
| 🔧 API | http://localhost:8000 |
| 📚 Swagger UI | http://localhost:8000/docs |
| 📖 ReDoc | http://localhost:8000/redoc |

---

## 💻 Локальная установка (для разработки)

### Backend

```bash
cd project11b-backend-svobodnaya

# Установка зависимостей
poetry install

# Настройка переменных окружения
export DATABASE_URL="postgresql+asyncpg://postgres:postgres@localhost:5432/taskflow"
export SECRET_KEY="your-secret-key-here"

# Запуск PostgreSQL (в отдельном терминале)
docker run -d \
  --name taskflow-db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=taskflow \
  -p 5432:5432 \
  postgres:15-alpine

# Запуск сервера
poetry run uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd project11b-web-svobodnaya

# Установка зависимостей
npm install

# Настройка API URL (опционально)
# Создайте .env.local с:
# VITE_API_URL=http://localhost:8000/api

# Запуск dev-сервера
npm run dev
```

### Mobile

1. Откройте `project11b-mobile-svobodnaya` в Android Studio
2. Дождитесь синхронизации Gradle
3. Настройте URL API в `RetrofitClient.kt`:

```kotlin
private const val BASE_URL = "http://10.0.2.2:8000/"  // Для эмулятора
// или
private const val BASE_URL = "http://YOUR_IP:8000/"  // Для реального устройства
```

4. Запустите на эмуляторе или устройстве

---

## ⚙️ Переменные окружения

### Backend

| Переменная | Описание | Значение по умолчанию |
|------------|----------|----------------------|
| `DATABASE_URL` | URL подключения к PostgreSQL | `postgresql+asyncpg://postgres:postgres@db:5432/taskflow` |
| `SECRET_KEY` | Секретный ключ для JWT | (обязательно задать) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Время жизни токена (мин) | `10080` (7 дней) |

### Пример `.env` файла

```env
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/taskflow
SECRET_KEY=your-super-secret-key-change-in-production-123
ACCESS_TOKEN_EXPIRE_MINUTES=10080
```

---

## 🔧 Конфигурация Docker Compose

### Структура `docker-compose.yaml`

```yaml
services:
  db:        # PostgreSQL база данных
  backend:   # FastAPI сервер
  frontend:  # Vue.js (nginx)
```

### Персистентность данных

Данные PostgreSQL сохраняются в Docker volume `postgres_data`.

```bash
# Просмотр volumes
docker volume ls

# Удаление данных (осторожно!)
docker volume rm pchmi_postgres_data
```

---

## 🔄 Обновление

### Обновление из Git

```bash
# Получить последние изменения
git pull origin main

# Пересобрать контейнеры
docker-compose up --build -d
```

### Миграция базы данных

При изменении моделей база данных пересоздаётся автоматически при запуске (development mode).

---

## ❓ Решение проблем

### Порт уже занят

```bash
# Найти процесс на порту
lsof -i :8000

# Или использовать другой порт
docker-compose -p taskflow up --build
```

### Ошибка подключения к БД

```bash
# Проверить статус контейнера PostgreSQL
docker-compose ps

# Посмотреть логи
docker-compose logs db
```

### Очистка и перезапуск

```bash
# Полная очистка
docker-compose down -v
docker system prune -f

# Пересборка с нуля
docker-compose up --build --force-recreate
```

---

[[← Назад на главную|Home]] | [[Быстрый старт →|Quick-Start]]

