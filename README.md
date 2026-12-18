# Блогикум. Часть 3

Учебный проект на Python 3.12 и Django 5.1.1. Пользователи ведут блог, прикрепляют изображения, планируют публикации и обсуждают записи в комментариях.

В ленте, профиле и категории на каждой странице помещается до 10 публикаций. Автор видит в своём профиле и отложенные записи, и записи, снятые с публикации. Только автор может редактировать и удалять свои материалы через сайт.

## Запуск в Windows PowerShell

Откройте папку, где находятся `requirements.txt` и `pytest.ini`. Выполните команды по порядку.

```powershell
py -3.12 -m venv venv
.\venv\Scripts\python.exe --version
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe blogicum/manage.py migrate
.\venv\Scripts\python.exe blogicum/manage.py runserver
```

Откройте [главную страницу](http://127.0.0.1:8000/). Остановить сервер можно сочетанием Ctrl+C.

На macOS и Linux создайте окружение командой `python3.12 -m venv venv` и используйте `venv/bin/python` вместо `.\venv\Scripts\python.exe`.

## Данные и администрирование

На новой базе можно загрузить примеры публикаций, категорий и местоположений из комплекта задания. Сделайте это до регистрации своих пользователей.

```powershell
.\venv\Scripts\python.exe blogicum/manage.py loaddata db.json
```

Чтобы добавлять категории и местоположения самостоятельно, создайте администратора и войдите в [панель управления](http://127.0.0.1:8000/admin/).

```powershell
.\venv\Scripts\python.exe blogicum/manage.py createsuperuser
```

## Проверки

```powershell
.\venv\Scripts\python.exe blogicum/manage.py check
.\venv\Scripts\python.exe blogicum/manage.py makemigrations --check --dry-run
.\venv\Scripts\python.exe -m pytest
.\venv\Scripts\python.exe -m flake8
```

## Локальные настройки

Время публикаций отображается по Москве. Восстановление пароля доступно после добавления почты в профиле. Письма со ссылками для сброса пароля сохраняются в `blogicum/sent_emails/`, изображения — в `blogicum/media/`. Эти каталоги и локальная база SQLite исключены из Git.

Проект настроен для локального запуска с `DEBUG = True`. Собственные страницы 404 и 500 Django показывает при `DEBUG = False`. При развёртывании на сервере задайте собственный ключ через переменную окружения `DJANGO_SECRET_KEY`, отключите отладку и настройте разрешённые хосты, статику и медиафайлы.
