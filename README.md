Command-Line Task Manager

Project Overview

The Command-Line Task Manager is a Python-based application designed to help users manage their daily tasks efficiently through a command-line interface.

It allows users to add, view, complete, delete, and filter tasks using simple commands.

Features

- Add new tasks with titles and due dates.
- Display all available tasks.
- Mark tasks as completed.
- Delete unwanted tasks.
- Filter tasks by status.
- Filter tasks by due date.
- Store task information using JSON.
- Use argparse subcommands for command execution.
- Automated testing using pytest.

Technologies Used

- Python 3
- Argparse
- JSON
- Pytest
- Visual Studio Code

Project Structure

command-line-task-manager/
│
├── task_manager.py
├── test_task_manager.py
├── tasks.json
└── README.md

Installation

1. Install Python 3.

2. Download or clone this repository.

3. Open the project folder in VS Code.

4. Open the terminal.

5. Install pytest:
   
   pip install pytest

Usage Instructions

1. Add a Task

python task_manager.py add --title "Study Python" --due 2026-12-20

2. View All Tasks

python task_manager.py list

3. Complete a Task

python task_manager.py complete --id 1

4. Delete a Task

python task_manager.py delete --id 1

5. Filter Tasks by Status

python task_manager.py list --status pending

python task_manager.py list --status completed

6. Filter Tasks by Due Date

python task_manager.py list --due 2026-12-20

Testing

This project uses pytest to verify its functionality.

Run the following command:

pytest -v test_task_manager.py

Test Cases

1. Test adding a task.
2. Test completing a task.
3. Test deleting a task.

All three tests passed successfully during development.

Expected Outcome

A functional command-line task management application that helps users organise tasks, track completion status, and manage due dates efficiently.

Conclusion

The Command-Line Task Manager demonstrates the practical use of Python programming, command-line argument handling, JSON file storage, and automated testing. It provides a simple and organised way to manage everyday tasks.
