# TaskMaster — To-Do List

A simple task manager built with Flask and SQLite. Add tasks with a priority, category, due date and notes, tick them off when they're done, and delete the ones you no longer need. Tasks are saved in a database, so they are still there when you reopen the app.

## Features

- Add a task with a priority (Important, Medium or Not that Important), a category, a due date and notes
- Mark tasks as complete or incomplete
- Delete tasks
- Unfinished tasks are listed first, newest on top
- Tasks are stored in a local SQLite database (`todo.db`)
- A small REST API behind the web page, so you can also use it from other tools

## Built with

- Python and Flask
- Flask-CORS
- SQLite
- HTML, JavaScript and Tailwind CSS for the front end

## Getting started

You need Python 3 installed.

```bash
# 1. Clone the project
git clone https://github.com/Mstar2-d/To-do.git
cd To-do

# 2. Install the requirements
pip install -r requirements.txt

# 3. Run the app
python app.py
```

Then open http://localhost:8000 in your browser. The database is created automatically the first time the app starts.

## API

| Method | Endpoint | What it does |
|--------|----------|--------------|
| GET | `/api/todos` | List all tasks |
| POST | `/api/todos` | Add a task. Send JSON with `task` (required), and optionally `priority`, `category`, `due_date` and `notes` |
| PATCH | `/api/todos/<id>` | Mark a task complete or incomplete. Send JSON with `completed` set to `true` or `false` |
| DELETE | `/api/todos/<id>` | Delete a task |

Example:

```bash
curl -X POST http://localhost:8000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"task": "Finish my portfolio", "priority": "Important", "category": "School"}'
```

## Project structure

```
To-do/
├── app.py            # Flask app, database setup and API routes
├── static/
│   └── index.html    # The web page
├── requirements.txt
└── todo.db           # SQLite database (created on first run)
```

## Ideas for later

- Edit a task after it has been added
- Filter tasks by category or priority
- Add user accounts so each person has their own list

## Author

Maryan P. David — [GitHub](https://github.com/Mstar2-d) · [LinkedIn](https://www.linkedin.com/in/maryan-david-55406129a)
