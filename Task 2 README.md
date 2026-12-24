# To-Do Manager with File Storage

## Project Description
This project develops a simple to-do management application using Python. Users can add, view, update and delete tasks. The application stores task information in a file so that the records remain available after the program is closed.

## Objectives
- Develop a task management application.
- Implement basic task operations.
- Store task information in a file.
- Retrieve previously saved tasks.
- Maintain data between program executions.

## Tools and Technologies
- Python
- JSON module
- Built-in file handling

## Methodology
1. Create a command-line menu.
2. Allow users to add new tasks.
3. Display the existing task list.
4. Provide options to update or delete tasks.
5. Save task information in a JSON file.
6. Load saved records when the program starts.
7. Handle missing or invalid storage files appropriately.

## How to Run
No external libraries are required.

Run the Python file:

```bash
python todo_manager.py
```

The program creates or updates its task storage file when required.

## Expected Output
The application displays a task management menu and allows users to manage their tasks. Previously saved tasks should remain available when the application is run again.

## Portfolio Check
Close and restart the program to verify that saved tasks are retained between runs.

## Conclusion
This project demonstrates file handling and data persistence in Python through a practical task management application.

## Author
M. Ayshwarya
