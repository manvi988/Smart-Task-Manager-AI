# Smart Task Manager AI

A desktop task-management application built with Python and Tkinter. It allows users to create an account, add tasks with due dates and priorities, mark tasks as completed, delete tasks, and view task analytics.

## Features

- User sign-up and login
- Create tasks with descriptions, due dates, and priority levels
- Mark tasks as completed or delete them
- Deadline-based priority handling
- Task recommendations with rotating reminder messages
- Analytics charts for task priority and completion status

## Tech Stack

- Python
- Tkinter for the desktop GUI
- tkcalendar for date selection
- Matplotlib for analytics charts
- JSON for local data storage

## Run locally

1. Install Python 3.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the application from this folder:

   ```bash
   python smart_task_manager.py
   ```

The app creates and updates `users.json` in the working directory to store local account and task data.

## Notes

This is a learning/prototype project. The current version stores passwords in plain text in a local JSON file, so do not use real or reused passwords. Authentication should be improved with password hashing before real-world use.
