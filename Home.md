# 🚀 TaskFlow — Система управления проектами

<div align="center">

![TaskFlow](https://img.shields.io/badge/TaskFlow-v1.0.0-ff6b00?style=for-the-badge&logo=task&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-3.4-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)

**Полнофункциональная система для управления проектами и задачами**

[🏠 Главная](#-о-проекте) • [📖 Документация](#-содержание-wiki) • [🚀 Быстрый старт](#-быстрый-старт) • [📱 Демо](#-демонстрация)

</div>

---

## 🎯 О проекте

**TaskFlow** — это современное приложение для управления проектами и задачами, разработанное с использованием передовых технологий. Система включает в себя REST API бэкенд, веб-приложение и мобильное Android-приложение.

### ✨ Ключевые возможности

| Функция | Описание |
|---------|----------|
| 🔐 **Аутентификация** | Безопасная регистрация и авторизация с JWT токенами |
| 📁 **Проекты** | Создание проектов с описанием и управление участниками |
| ✅ **Задачи** | CRUD операции с задачами, статусы, сложность, назначение ответственных |
| 👥 **Команды** | Добавление участников в проекты, совместная работа |
| 📊 **Kanban-доска** | Визуализация задач по колонкам статусов |
| 📋 **Список задач** | Альтернативный режим отображения в виде списка |

---

## 🏗️ Архитектура

```
┌─────────────────────────────────────────────────────────────────┐
│                        🌐 Клиенты                                │
├─────────────────────────────┬───────────────────────────────────┤
│   💻 Vue.js Web App         │      📱 Android App (Compose)     │
│   • Vue Router              │      • Jetpack Compose            │
│   • Pinia                   │      • Retrofit                   │
│   • Axios                   │      • Material 3                 │
└─────────────────────────────┴───────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     🔧 FastAPI Backend                           │
│   • REST API               • JWT Authentication                  │
│   • SQLAlchemy ORM         • Pydantic Validation                │
│   • Async/Await            • bcrypt Password Hashing            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     🗄️ PostgreSQL Database                       │
│   • Users          • Projects         • Tasks                   │
│   • ProjectMembers                                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📚 Содержание Wiki

### 📘 Начало работы
- [[Установка и настройка|Installation]] — Пошаговая инструкция развёртывания
- [[Быстрый старт|Quick-Start]] — Запуск за 5 минут

### 🔧 Техническая документация
- [[Архитектура проекта|Architecture]] — Детальное описание архитектуры
- [[API Reference|API-Reference]] — Полная документация REST API
- [[Модели данных|Data-Models]] — Структура базы данных

### 👨‍💻 Для разработчиков
- [[Руководство разработчика|Development]] — Настройка окружения для разработки
- [[Тестирование|Testing]] — Написание и запуск тестов
- [[CI/CD Pipeline|CI-CD]] — Автоматизация сборки и деплоя

### 📱 Клиентские приложения
- [[Web Frontend|Web-Frontend]] — Vue.js веб-приложение
- [[Mobile App|Mobile-App]] — Android приложение

---

## 🚀 Быстрый старт

### Требования
- Docker & Docker Compose
- Git

### Запуск одной командой

```bash
# Клонировать репозиторий
git clone https://github.com/fpmi-hci-2025/project11b-svobodnaya.git
cd project11b-svobodnaya

# Запустить весь стек
docker-compose up --build
```

### Доступ к сервисам

| Сервис | URL | Описание |
|--------|-----|----------|
| 🌐 Web App | http://localhost:8080 | Веб-интерфейс |
| 🔧 API | http://localhost:8000 | REST API |
| 📚 Swagger | http://localhost:8000/docs | Документация API |
| 🗄️ PostgreSQL | localhost:5432 | База данных |

---

## 🎨 Дизайн

Приложение выполнено в современном стиле с использованием **оранжевой цветовой схемы**:

| Элемент | Цвет | HEX |
|---------|------|-----|
| 🟠 Primary | Orange | `#FF6B00` |
| 🟡 Light | Light Orange | `#FF8C42` |
| 🔴 Dark | Dark Orange | `#E55B00` |
| ⚫ Background | Dark | `#1A1A2E` |
| ⚪ Surface | Light Surface | `#16213E` |

---

## 📱 Демонстрация

### Экраны приложения

| Экран | Описание |
|-------|----------|
| 🔐 **Login** | Страница входа в систему |
| 📝 **Register** | Регистрация нового пользователя |
| 📁 **Projects** | Список проектов пользователя |
| 📊 **Project Detail** | Детали проекта с задачами (Kanban/List) |

---

## 🛠️ Технологический стек

### Backend
| Технология | Версия | Назначение |
|------------|--------|------------|
| Python | 3.12 | Язык программирования |
| FastAPI | 0.115+ | Web framework |
| SQLAlchemy | 2.0 | ORM |
| PostgreSQL | 15 | База данных |
| JWT | - | Аутентификация |

### Frontend
| Технология | Версия | Назначение |
|------------|--------|------------|
| Vue.js | 3.4 | UI framework |
| Vue Router | 4.2 | Маршрутизация |
| Pinia | 2.1 | State management |
| Vite | 5.0 | Build tool |

### Mobile
| Технология | Версия | Назначение |
|------------|--------|------------|
| Kotlin | 1.9+ | Язык программирования |
| Jetpack Compose | - | UI toolkit |
| Retrofit | 2.9 | HTTP client |
| Material 3 | - | Design system |

---

## 👥 Команда

| Роль | Участник | Информация |
|------|----------|-------|
| Backend Developer | Гончаров С.В. | [@redfox193](https://github.com/redfox193) |
| Technical Writer & UX-researcher | Довгий А.С. | [@ihuod](https://github.com/ihuod)|
| Android developer & Team Lead | Игнатчик У.С. | [@ulianych](https://github.com/ulianych)|
| UI/UX Designer | Шрубок А.В. | [@chernikaker](https://github.com/chernikaker)|

---

## 📄 Лицензия

Этот проект разработан в рамках курса ПЧМИ (Проектирование человеко-машинного интерфейса).

---
