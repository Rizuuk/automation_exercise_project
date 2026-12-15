# automation_exercise_project

[![Run Automated Tests](https://github.com/Rizuuk/automation_exercise_project/actions/workflows/tests.yml/badge.svg)](https://github.com/Rizuuk/automation_exercise_project/actions/workflows/tests.yml)

📊 **[Посмотреть актуальный Allure-отчет](https://rizuuk.github.io/automation_exercise_project/)**


Это гибридный фреймворк автоматизации UI и API для e-commerce платформы [automationexercise.com](https://automationexercise.com). Проект разработан для демонстрации навыков построения поддерживаемой тестовой архитектуры: в нем реализованы паттерн Page Object Model, генерация тестовых данных, независимый запуск проверок, CI/CD в GitHub Actions и отчетность в Allure.

## Стек технологий

* **Язык:** Python 3.13+
* **Тестовый фреймворк:** Pytest
* **UI-автоматизация:** Playwright
* **Архитектура:** Page Object Model (POM)
* **Генерация данных:** Faker
* **Отчетность и CI/CD:** Allure Report, GitHub Actions

## Покрытие тестами

* **UI-тесты:** регистрация нового пользователя, оформление покупки, удаление аккаунта, проверка полного жизненного цикла пользователя.
* **API-тесты:** получение списка и поиск товаров, проверка полного жизненного цикла пользователя через REST API.

## Установка и запуск

### Предварительные требования
* Python 3.13 или выше
* Git

### 1. Клонирование репозитория
```bash
git clone https://github.com/Rizuuk/automation_exercise_project.git
cd automation_exercise_project
```

### 2. Настройка окружения и установка зависимостей
```bash
# Создание и активация виртуального окружения
python -m venv venv
source venv/bin/activate  # для Linux/macOS
venv\Scripts\activate     # для Windows

# Установка библиотек
pip install -r requirements.txt

# Установка браузеров для Playwright
playwright install
```

### 3. Запуск тестов и генерация отчета
```bash
# Запуск всех тестов с сохранением результатов для Allure
pytest --alluredir=allure-results

# Запуск только UI или только API тестов
pytest -m ui
pytest -m api

# Открытие отчета Allure в браузере
allure serve allure-results
```

### 4. Запуск в Docker (альтернативный способ)
Если установлен Docker, можно запустить тесты в изолированном контейнере без настройки локального окружения:
```bash
# Сборка образа и запуск всех тестов
docker-compose up --build
```

## Структура проекта
```
automation_exercise_project
├── .github/workflows/
├── clients/
│   ├── account_client.py
│   ├── base_client.py
│   └── products_client.py
├── pages/
│   ├── account_creation_page.py
│   ├── auth_page.py
│   ├── base_page.py
│   ├── cart_page.py
│   ├── checkout_page.py
│   ├── deleted_account_page.py
│   ├── final_account_creation_page.py
│   ├── home_page.py
│   ├── payment_done_page.py
│   ├── payment_page.py
│   └── products_page.py
├── tests/
│   ├─ ui/
│   │	├── test_delete_account.py
│   │	├── test_purchase.py
│   │	├── test_registration.py
│   │   └── test_user_lifecycle.py
│   └─ api/
│   	├── test_account_api.py
│   	└── test_products_api.py
├── conftest.py
├── pytest.ini
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```