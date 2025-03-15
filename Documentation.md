### Інтсрукція щодо розгортання проєкту
0) Клонуємо репозиторій  в локальну папку

1) Віртуальне середовище створюємо за допомогою Pip
> `pip install pipenv`
> `pipenv shell`
> `pip install -r requirements.txt`

або Poetry
> `poetry install`
> читає файли pyproject.toml та poetry.lock і створює віртуальне середовище із залежностями та необхідними пакетами

2) Запустити Docker на локальному комп'ютері а в ньому запустити контейнер Postgres
3) Управління БД здійснвати через DBeaver.
4) Створити окрему БД з назвою personal_assistant
5) Створити файл .env та прописати credentials
6) Мігруємо поля в базу даних `python manage.py migrate`