# 4.8-django

**Стек:** Django

## Структура
- `db.sqlite3`
- `manage.py`
- `myapp`
- `myproject`

## Запуск
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install django djangorestframework
python manage.py migrate
python manage.py runserver
```
