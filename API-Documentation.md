# Task Management APIs

This section provides detailed documentation for each API endpoint used in the Task Management System. The APIs enable CRUD operations for managing tasks.

## 1. Create Task

    Method: POST
    Endpoint: /tasks
    Description: Adds a new task to the system.

Request Body:

{
  "title": "New Task",
  "description": "Description of the task"
}

Response:

    Status: 201 Created
    Body:

{
  "taskId": "12345",
  "title": "New Task",
  "description": "Description of the task",
  "status": "Pending",
  "createdAt": "2024-12-15T12:00:00Z"
}

Error Responses:

    400 Bad Request: If title is missing or invalid.

    {
      "error": "Task title is required."
    }

## 2. Get All Tasks

    Method: GET
    Endpoint: /tasks
    Description: Retrieves a list of all tasks.

Response:

    Status: 200 OK
    Body:

[
  {
    "taskId": "12345",
    "title": "Task 1",
    "description": "Description 1",
    "status": "Pending",
    "createdAt": "2024-12-15T12:00:00Z"
  },
  {
    "taskId": "67890",
    "title": "Task 2",
    "description": "Description 2",
    "status": "Completed",
    "createdAt": "2024-12-14T10:00:00Z"
  }
]

Error Responses:

    500 Internal Server Error: If there’s an issue retrieving tasks.

## 3. Get Task by ID

    Method: GET
    Endpoint: /tasks/{id}
    Description: Fetches the details of a specific task by its taskId.

Request Parameters:

    id: The unique identifier of the task.

Response:

    Status: 200 OK
    Body:

{
  "taskId": "12345",
  "title": "Task 1",
  "description": "Description 1",
  "status": "Pending",
  "createdAt": "2024-12-15T12:00:00Z"
}

Error Responses:

    404 Not Found: If the task with the specified id doesn’t exist.

    {
      "error": "Task not found."
    }

## 4. Update Task

    Method: PUT
    Endpoint: /tasks/{id}
    Description: Updates the details of an existing task.

Request Parameters:

    id: The unique identifier of the task to be updated.

Request Body:

{
  "title": "Updated Task Title",
  "description": "Updated description",
  "status": "Completed"
}

Response:

    Status: 200 OK
    Body:

{
  "taskId": "12345",
  "title": "Updated Task Title",
  "description": "Updated description",
  "status": "Completed",
  "updatedAt": "2024-12-15T15:00:00Z"
}

Error Responses:

    400 Bad Request: If the input data is invalid.

    {
      "error": "Invalid task data."
    }

    404 Not Found: If the task doesn’t exist.

## 5. Delete Task

    Method: DELETE
    Endpoint: /tasks/{id}
    Description: Deletes a specific task by its taskId.

Request Parameters:

    id: The unique identifier of the task to delete.

Response:

    Status: 204 No Content

Error Responses:

    404 Not Found: If the task with the specified id doesn’t exist.

    {
      "error": "Task not found."
    }

## Authentication and Authorization (Optional)

If the API includes user authentication:

    Use JWT tokens or API keys for secured access.
    Add the following to the request headers:

    {
      "Authorization": "Bearer <your-jwt-token>"
    }

## Testing the APIs
Using Postman:

    Create Task:
        Method: POST
        URL: https://<your-api-gateway-id>.execute-api.us-east-1.amazonaws.com/tasks
        Body (JSON):

    {
      "title": "New Task",
      "description": "Description of the task"
    }

Get All Tasks:

    Method: GET
    URL: https://<your-api-gateway-id>.execute-api.us-east-1.amazonaws.com/tasks

Update Task:

    Method: PUT
    URL: https://<your-api-gateway-id>.execute-api.us-east-1.amazonaws.com/tasks/12345
    Body (JSON):

        {
          "title": "Updated Task",
          "description": "Updated task description",
          "status": "Completed"
        }

    Delete Task:
        Method: DELETE
        URL: https://<your-api-gateway-id>.execute-api.us-east-1.amazonaws.com/tasks/12345

## Additional Features (Optional)

    Pagination:
        Endpoint: /tasks?page=1&limit=10
        Response includes paginated results with metadata (e.g., total tasks, current page).
    Search and Filter:
        Endpoint: /tasks?status=Completed
        Response filters tasks based on query parameters.
    Sort:
        Endpoint: /tasks?sort=createdAt&order=desc
        Response sorts tasks by the specified attribute and order.