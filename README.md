clg/
│
├─ clg/          # Django project folder
│  ├─ settings.py
│  ├─ urls.py
│  └─ wsgi.py
│
├─ myapp/        # Django app
│
├─ db.sqlite3    # SQLite database
├─ manage.py
├─ requirements.txt
└─ README.md


#1 Clone the repository
git clone https://github.com/vishwa-cell/CODE-Game.git
cd CODE-Game

#2 Create a virtual environment
python -m venv venv

#3 Activate the virtual environment
venv\Scripts\activate


#4 Install dependencies
pip install -r requirements.txt

#5 Apply migrations
python manage.py migrate


#6 Run the development server
python manage.py runserver
