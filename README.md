# In-Memory Todo List

This is a simple, command-line-based todo application that stores tasks in memory.

## Features

*   **Add Task**: Add a new task with a title and description.
*   **List Tasks**: View all tasks in a formatted table.
*   **Update Task**: Modify the title and description of an existing task.
*   **Delete Task**: Remove a task from the list.
*   **Mark as Complete/Incomplete**: Change the status of a task.

## Setup

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd todo-in-memory
    ```

2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    ```

3.  **Activate the virtual environment:**
    *   **Windows:**
        ```bash
        venv\Scripts\activate
        ```
    *   **macOS/Linux:**
        ```bash
        source venv/bin/activate
        ```

4.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## How to Run

To start the application, run the following command in your terminal:

```bash
python -m src.main
```

You will be presented with a menu of options to manage your todo list.
