<img width="607" height="500" alt="image" src="https://github.com/user-attachments/assets/bd91e664-93f9-4ba9-be64-f248047bda60" /># edu_portal_project
Устанавливаем PyCharm Community 
Во время установки не забудьте установить галочки для добавления ассоциаций для .py и функцию открытия проекта из папки.
Открываем проект из каталога, и заходим в терминал.
Нужно поочереди выполнить несколько команд:
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
Далее можно запустить проект командой
python manage.py runserver
Сайт будет доступен по адресу http://127.0.0.1:8000/
Админака http://127.0.0.1:8000/ HYPERLINK "http://127.0.0.1:8000/admin"admin
