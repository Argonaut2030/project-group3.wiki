Інтсрукція щодо розгортання проєкту
### 0)Клонуємо репозиторій  в локальну папку
>git clone https://github.com/Argonaut2030/project-group3

### 1) Віртуальне середовище створюємо за допомогою Pip
> `pip install pipenv`
> `pipenv shell`
> `pip install -r requirements.txt`

або Poetry
> `poetry install`
> читає файли pyproject.toml та poetry.lock і створює віртуальне середовище із залежностями та необхідними пакетами

### 3) Розгортання БД
    Запустити Docker на локальному комп'ютері а в ньому запустити контейнер Postgres
    Управління БД здійснвати через DBeaver.
    Створити окрему БД з назвою personal_assistant
### 4) Docker Composer
### 5) Створити файл .env та прописати credentials по  шаблону
### 6) Мігруємо поля в базу даних `python manage.py migrate`