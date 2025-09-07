# REST API для контактів

Цей проєкт є REST API для зберігання та керування контактами, створений за допомогою FastAPI та SQLAlchemy.

## Функціональність

*   Створення, читання, оновлення та видалення контактів.
*   Пошук контактів за іменем, прізвищем або електронною поштою.
*   Отримання списку контактів з днями народження на найближчі 7 днів.
*   Автоматична документація Swagger.

## Вимоги

*   Python 3.7+
*   PostgreSQL
*   Pipenv

## Встановлення

1.  **Клонуйте репозиторій:**
    ```bash
    git clone <repository-url>
    cd goit-pythonweb-hw-08
    ```

2.  **Встановіть залежності:**
    ```bash
    pipenv install
    ```

3.  **Налаштуйте базу даних:**
    *   Переконайтеся, що у вас запущений сервер PostgreSQL. Ви можете використовувати наступну команду Docker для запуску контейнера PostgreSQL:
        ```bash
        docker run --name some-postgres -p 5432:5432 -e POSTGRES_PASSWORD=mysecretpassword -d postgres
        ```
    *   Створіть базу даних з назвою `contacts_db`. Ви можете використовувати наступну команду:
        ```bash
        docker exec -it some-postgres psql -U postgres -c "CREATE DATABASE contacts_db"
        ```
    *   За потреби оновіть рядок підключення до бази даних у `src/database.py`.

## Використання

1.  **Запустіть додаток:**
    ```bash
    pipenv run uvicorn src.main:app --reload
    ```

2.  **Доступ до документації API:**
    Відкрийте браузер і перейдіть за адресою `http://127.0.0.1:8000/docs`.

## Кінцеві точки API

*   `POST /api/contacts/`: Створити новий контакт.
*   `GET /api/contacts/`: Отримати список усіх контактів.
*   `GET /api/contacts/search`: Пошук контактів.
*   `GET /api/contacts/birthdays`: Отримати контакти з майбутніми днями народження.
*   `GET /api/contacts/{contact_id}`: Отримати один контакт за ідентифікатором.
*   `PUT /api/contacts/{contact_id}`: Оновити існуючий контакт.
*   `DELETE /api/contacts/{contact_id}`: Видалити контакт.