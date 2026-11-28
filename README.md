<p align="center">
  <img src=".github/assets/banner.png" alt="Flask To-Do App" width="100%"/>
</p>

<h1 align="center">Flask To-Do App</h1>

<p align="center"><i>A clean task manager with full CRUD, Flask-SQLAlchemy and Jinja2</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/License-MIT-16a34a?style=for-the-badge" alt="License"/>
</p>

<p align="center">
  <a href="#-features"><b>Features</b></a> · <a href="#-getting-started"><b>Getting started</b></a> · <a href="https://my-portfolio-main-anwar.vercel.app"><b>Author</b></a>
</p>

---

## 📝 Overview

A clean, lightweight task manager built with **Flask**. Tasks are stored in **SQLite** through
**Flask-SQLAlchemy** and rendered with **Jinja2** templates, which makes it a compact example of
the full request → database → template cycle.

## ✨ Features

- Create, list, update and delete tasks (full CRUD)
- Tasks are timestamped automatically on creation
- Server-rendered pages with template inheritance (`base.html`)
- Zero front-end build step

## 🧰 Tech Stack

Python · Flask 3 · Flask-SQLAlchemy · SQLAlchemy 2 · SQLite · Jinja2

## 🚀 Getting Started

```bash
git clone https://github.com/reyan2541/flask-todo-app.git
cd flask-todo-app
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create the database once:

```bash
python -c "from app import app, db; app.app_context().push(); db.create_all()"
```

Run the app and open http://127.0.0.1:5000:

```bash
python app.py
```

## 🔗 Routes

| Route | Method | Action |
|---|---|---|
| `/` | GET / POST | List tasks / add a task |
| `/update/<id>` | GET / POST | Edit a task |
| `/delete/<id>` | GET | Delete a task |

## 🗂️ Project Structure

```
flask-todo-app/
├── app.py             # Flask app, Todo model and routes
├── templates/         # base.html, index.html, update.html
├── static/            # CSS
└── requirements.txt
```

---

## 👤 Author

**Anwar Gashaw Yimam**: AI Engineer & Full-Stack Developer · MSc in Artificial Intelligence, Addis Ababa University

<p>
  <a href="https://my-portfolio-main-anwar.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0f766e?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/anwar-gashaw-yimam-518335260/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/reyan2541"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>

## 📄 License

Released under the [MIT License](LICENSE). If this project helped you, consider giving it a ⭐.
