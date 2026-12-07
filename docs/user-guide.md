# TaskFlow user guide

## Product overview

TaskFlow is a simple task management application. You use it to keep a list of tasks, mark tasks as complete, and remove tasks you no longer need.

TaskFlow runs as a local web service. It doesn't have a graphical interface. You work with tasks by sending requests to the service, either from a command-line tool such as `curl` or from your own application.

Use TaskFlow if you:

- Want a simple way to track tasks on your own computer.
- Are testing or learning how a task management API works.

> **Note:** TaskFlow stores tasks in memory only. When you stop the application, all tasks are deleted. TaskFlow doesn't include user accounts, so anyone who can reach the service can view and change its tasks.

## Before you begin

Make sure you have the following:

- **Python** installed on your computer. The application is written in Python.
- **pip**, the Python package installer. pip is included with most Python installations.
- **The TaskFlow files.** You need the `taskflow-demo` folder, which contains `app.py`, `requirements.txt`, and `README.md`.
- **A way to send web requests.** The examples in this guide use `curl`, which is included with Windows 10 and later, macOS, and most Linux distributions. You can also use any other HTTP client, such as Postman.

## Get started

1. Open a terminal and go to the `taskflow-demo` folder.

2. Install the required package:

   ```bash
   pip install -r requirements.txt
   ```

3. Start the application:

   ```bash
   python app.py
   ```

4. Keep the terminal window open. The application runs as long as the terminal is open.

5. To confirm that TaskFlow is running, list tasks. The service starts with an empty list, so the response is `[]`:

   ```bash
   curl http://127.0.0.1:5000/tasks
   ```

The service listens on `http://127.0.0.1:5000` by default. Use this address in all examples in this guide.

To stop TaskFlow, return to the terminal window and press **Ctrl+C**.

## Create a task

To create a task, send a request with a task title. You can also add an optional description and an optional priority.

1. Send a `POST` request to `/tasks`. Include a JSON body that contains a `title` value. To add a description, include a `description` value:

   ```bash
   curl -X POST http://127.0.0.1:5000/tasks \
     -H "Content-Type: application/json" \
     -d '{"title": "Buy milk", "description": "Two liters of whole milk"}'
   ```

2. Check the response. TaskFlow returns the new task with an ID, the title, the description, the priority, and a `completed` value set to `false`:

   ```json
   {
     "id": 1,
     "title": "Buy milk",
     "description": "Two liters of whole milk",
     "priority": "medium",
     "completed": false
   }
   ```

If you don't include a `description` value, TaskFlow saves the task with an empty description (`""`).

If you don't include a `priority` value, TaskFlow saves the task with the priority `medium`. To set a different priority, include a `priority` value in the JSON body, for example `"priority": "high"`. TaskFlow doesn't check the value, so it accepts any value you send and returns that value in the response.

TaskFlow assigns each new task a unique ID. The ID increases by one for each task you create. You need the ID to complete or delete a task.

**Requirements for a title:**

- The request must include a `title` value.
- The title can't be empty.

If the title is missing or empty, TaskFlow returns an error. See [Troubleshooting](#troubleshooting).

## View tasks

To view all tasks, send a `GET` request to `/tasks`:

```bash
curl http://127.0.0.1:5000/tasks
```

TaskFlow returns a list of all tasks in the order you created them:

```json
[
  {
    "id": 1,
    "title": "Buy milk",
    "description": "Two liters of whole milk",
    "priority": "medium",
    "completed": false
  },
  {
    "id": 2,
    "title": "Write report",
    "description": "",
    "priority": "medium",
    "completed": true
  }
]
```

If you haven't created any tasks, or if you deleted all of them, TaskFlow returns an empty list: `[]`.

### Filter tasks by priority

To view only the tasks with a specific priority, add a `priority` query parameter to the request. Use one of the following values: `low`, `medium`, or `high`.

```bash
curl "http://127.0.0.1:5000/tasks?priority=high"
```

TaskFlow returns only the tasks whose priority matches the value you specify, in the order you created them. If no task has that priority, TaskFlow returns an empty list: `[]`.

The filter is case-sensitive and matches the stored priority exactly. Use lowercase values. When you create a task, TaskFlow doesn't check the priority value. A task created with `"priority": "High"` is stored as `High`, so `?priority=high` doesn't return it.

If you specify a value other than `low`, `medium`, or `high`, TaskFlow returns an error. See [Troubleshooting](#troubleshooting).

TaskFlow doesn't provide a way to view a single task or sort tasks.

### Filter tasks by completion status

To view only completed tasks or only incomplete tasks, add a `completed` query parameter to the request. Use one of the following values: `true` or `false`.

To view completed tasks, send:

```bash
curl "http://127.0.0.1:5000/tasks?completed=true"
```

To view incomplete tasks, send:

```bash
curl "http://127.0.0.1:5000/tasks?completed=false"
```

TaskFlow returns only the tasks whose completion status matches the value you specify, in the order you created them. If no task matches, TaskFlow returns an empty list: `[]`.

The `completed` value must be lowercase. For example, `True` and `yes` return an error. An empty value also returns an error. See [Troubleshooting](#troubleshooting).

### Combine filters

You can use the `priority` and `completed` query parameters in the same request. Separate them with an ampersand (`&`). TaskFlow returns only the tasks that match both values.

To view incomplete high-priority tasks, send:

```bash
curl "http://127.0.0.1:5000/tasks?priority=high&completed=false"
```

If you omit both parameters, TaskFlow returns all tasks.

## Complete a task

To mark a task as complete, send a `PUT` request to `/tasks/<id>/complete`. Replace `<id>` with the ID of the task.

```bash
curl -X PUT http://127.0.0.1:5000/tasks/1/complete
```

TaskFlow returns the updated task, with `completed` set to `true`:

```json
{
  "id": 1,
  "title": "Buy milk",
  "description": "Two liters of whole milk",
  "priority": "medium",
  "completed": true
}
```

If you complete a task that is already complete, TaskFlow returns the task again. The task remains complete.

TaskFlow doesn't provide a way to mark a completed task as incomplete.

If no task has the ID you specify, TaskFlow returns an error. See [Troubleshooting](#troubleshooting).

## Delete a task

To delete a task, send a `DELETE` request to `/tasks/<id>`. Replace `<id>` with the ID of the task.

```bash
curl -X DELETE http://127.0.0.1:5000/tasks/1
```

If the task exists, TaskFlow deletes it and returns no content. The response is empty, with a status code of 204.

Deleted tasks can't be restored. TaskFlow doesn't assign a deleted task's ID to a new task.

If no task has the ID you specify, TaskFlow returns an error. See [Troubleshooting](#troubleshooting).

## Troubleshooting

The following errors are defined in the TaskFlow source code.

| Message | When it appears | What to do |
|---|---|---|
| `A task title is required.` (HTTP 400) | You create a task without a `title` value, or the `title` value is empty. | Include a non-empty `title` in the JSON body of your request. |
| `Task not found.` (HTTP 404) | You complete or delete a task, and no task has the ID you specified. | Run `GET /tasks` to view the current tasks and their IDs. Then use an ID from the list. Note that the ID is missing if you deleted the task or restarted TaskFlow. |
| `Invalid priority. Use low, medium, or high.` (HTTP 400) | You filter tasks with a `priority` value other than `low`, `medium`, or `high`. This includes an empty value. | Use one of the three lowercase values in the `priority` query parameter. |
| `Invalid completed value. Use true or false.` (HTTP 400) | You filter tasks with a `completed` value other than `true` or `false`. This includes an empty value. | Use `true` or `false`, in lowercase, in the `completed` query parameter. |
