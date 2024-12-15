# System Architecture for Task Management System

The architecture of the Task Management System is designed to be fully serverless, scalable, and cost-efficient. It consists of frontend, backend and deployment pipelines working together seamlessly to deliver an efficient task management solution.

## 1. Overview of Architecture

The architecture is divided into the following layers:

    Frontend:
        React Single Page Application (SPA) for the user interface.
    Backend:
        Serverless APIs powered by AWS API Gateway, AWS Lambda, and DynamoDB.
    Deployment:
        Static hosting of the frontend on S3, accelerated by CloudFront.
    CI/CD Pipeline:
        Automated build, test, and deployment using GitHub Actions or Jenkins.

## 2. Architecture Diagram

Here’s a high-level view of the system architecture (verbal description, as visual diagrams cannot be directly drawn here):

    Frontend:
        Hosted on S3 and delivered via CloudFront for low-latency, global content delivery.
        The browser communicates with the backend using REST APIs exposed via AWS API Gateway.

    Backend:
        AWS API Gateway acts as the entry point for all API requests from the frontend.
        AWS Lambda functions are invoked by the API Gateway to handle business logic.
        DynamoDB is used for persisting task-related data, such as task titles, descriptions, and statuses.

    CI/CD Pipeline:
        A pipeline automates code testing, building, and deployment for both frontend and backend components.

## 3. Frontend Architecture

The frontend is a React SPA (Single Page Application) that dynamically updates the UI without reloading the page.
Key Components:

    React:
        Used to build the user interface.
        Component-based architecture for modular and reusable code.
    State Management:
        useState:
            Manages local state for components such as task lists, form inputs, and UI states.
        Optional scalability using libraries like Redux or Context API for global state management.
    Interaction with Backend:
        Makes HTTP requests to the backend via Axios or the Fetch API.
        Fetches task data and sends updates via RESTful API calls.

## Frontend Hosting:

    Hosted on an S3 bucket as a static website.
    Delivered globally using CloudFront for improved performance and reduced latency.

## 4. Backend Architecture

The backend is designed with AWS serverless services for scalability, performance, and low operational cost.
Key Components:

    API Gateway:
        Acts as the single entry point for all client API requests.
        Routes requests to specific Lambda functions based on the endpoint and HTTP method.
        Features:
            CORS: Enables communication between the React app and API Gateway.
            Authentication (optional): Integrates with AWS Cognito or other identity providers for secure user access.

    AWS Lambda:
        Stateless serverless functions to handle business logic.
        Functions include:
            POST /tasks: Create a new task in DynamoDB.
            GET /tasks: Fetch all tasks.
            PUT /tasks/{id}: Update an existing task.
            DELETE /tasks/{id}: Delete a task.
        Autoscaling ensures high availability even during peak traffic.

    DynamoDB:
        A NoSQL database used to store tasks as key-value pairs.
        Table Design:
            Table Name: Tasks
            Partition Key: taskId (unique identifier for each task).
            Attributes: title, description, status, createdAt.

## 5. Deployment Architecture

The deployment strategy uses AWS services for hosting and global distribution of both the frontend and backend.
Frontend Deployment:

    S3 Bucket:
        Stores the static files of the React app (e.g., index.html, CSS, JS).
        Configured for public access to serve the application.
    CloudFront:
        Caches and delivers the app's static files globally with low latency.
        Supports HTTPS and custom domains.

Backend Deployment:

    Lambda Deployment:
        Each Lambda function is packaged as a .zip file and uploaded to AWS.
        API Gateway endpoints are configured to trigger these functions.
    CI/CD Integration:
        Automates Lambda deployment with tools like AWS CLI, Serverless Framework, or Terraform.

## 6. CI/CD Pipeline

The CI/CD pipeline automates testing, building, and deploying both the frontend and backend components.
Key Components:

    Frontend Pipeline:
        Triggered on code pushes to the main branch.
        Steps:
            Install dependencies (npm install).
            Run tests (npm test).
            Build the app (npm run build).
            Deploy build artifacts to S3 (aws s3 sync build/ s3://your-bucket-name --delete).

    Backend Pipeline:
        Triggered on backend changes or Lambda updates.
        Steps:
            Package Lambda code as .zip.
            Deploy to AWS Lambda (aws lambda update-function-code).
            Test API endpoints (using tools like Postman or automated API tests).

## Pipeline Tool:

    GitHub Actions:
        Native integration with GitHub for automated workflows.


## 7. Benefits of This Architecture

    Serverless Backend:
        Reduces operational overhead with automatic scaling and pay-as-you-go pricing.
    Static Frontend Hosting:
        Optimized for fast delivery with S3 and CloudFront.
    CI/CD Automation:
        Ensures faster and error-free deployments.
    Global Distribution:
        CloudFront delivers content with minimal latency worldwide.
    High Availability:
        Leveraging AWS-managed services ensures 99.9% uptime and reliability.

<img width="577" alt="image" src="https://github.com/user-attachments/assets/6ba68b4b-452c-4b5c-9d19-b85ea4c7e725" />

## Backend Architecture

<img width="830" alt="image" src="https://github.com/user-attachments/assets/5a819432-e87d-4db9-97a3-49b0308ebc6a" />

