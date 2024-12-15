# Setup Instructions: Detailed Guide for Local Setup and Production Deployment

This section provides step-by-step instructions for setting up the Task Management System project locally and deploying it to production.

## Frontend Setup

1. Prerequisites

    Node.js Installed:
        Install Node.js from the [official website](https://nodejs.org/). The latest LTS version is recommended.
        Verify the installation:

        node -v
        npm -v

    React Knowledge:
        Familiarity with React concepts like components, state management, and hooks will be helpful.

2. Clone the Repository

    Open your terminal.
    Clone the repository using Git:

git clone https://github.com/your-repo/task-manager.git

Navigate to the project directory:

    cd task-manager

3. Install Dependencies

    Install the required npm packages:

    npm install

    This will download and configure all dependencies listed in package.json.

4. Start the Development Server

    Run the development server:

    npm start

    Open the app in your browser at http://localhost:3000.

5. Build for Production

    Build the optimized production-ready version of the app:

    npm run build

    This will create a build/ directory containing static files ready for deployment.

6. Deploy the Frontend

    Upload the build/ folder to an S3 bucket and configure CloudFront for global content delivery.
    Refer to the Frontend Deployment section in the architecture setup.

## Backend Setup

1. Prerequisites

Before proceeding, ensure you have:

    AWS Account:
        Access to the AWS Management Console.
    AWS CLI Installed:
        Install the AWS CLI from the official website.
        Configure AWS CLI with your credentials:

        aws configure

        Provide:
            Access Key ID
            Secret Access Key
            Default Region (e.g., us-east-1)

2. AWS Services Setup
Step 1: Create an S3 Bucket

    Go to the S3 Dashboard in the AWS Management Console.
    Click Create Bucket.
    Enter a unique bucket name (e.g., task-manager-frontend).
    Configure the bucket:
        Enable Static Website Hosting under Properties.
        Set the bucket policy to allow public access (if using for static content).
    Upload the build/ folder to this bucket.

Step 2: Set Up DynamoDB

    Go to the DynamoDB Dashboard.
    Create a new table:
        Table Name: TasksTable
        Partition Key: taskId (String)
    Enable auto-scaling for read and write capacity.

Step 3: Create Lambda Functions

    Navigate to the Lambda Dashboard.
    Create functions for:
        POST /tasks (Create Task)
        GET /tasks (Fetch All Tasks)
        PUT /tasks/{id} (Update Task)
        DELETE /tasks/{id} (Delete Task)
    Configure each Lambda function:
        Runtime: Node.js
        Code: Upload a .zip file containing the backend logic.
        Add the following environment variables:
            TABLE_NAME: TasksTable

Step 4: Set Up API Gateway

    Go to the API Gateway Dashboard.
    Create a new HTTP API or REST API:
        Resources:
            /tasks (Parent resource)
            /tasks/{id} (Child resource for task-specific operations)
        Methods:
            POST, GET, PUT, DELETE
        Link each method to the corresponding Lambda function.
    Deploy the API and note the Invoke URL.

3. Using Terraform (Optional)
Step 1: Clone Terraform Configuration

If you're using Terraform for infrastructure as code:

    Clone the Terraform configuration repository:

    git clone https://github.com/your-repo/terraform-config.git
    cd terraform-config

Step 2: Apply Terraform Configuration

    Initialize Terraform:

terraform init

Apply the configuration:

    terraform apply

    Confirm by typing yes when prompted.

Terraform will automatically create:

    S3 bucket for static hosting.
    DynamoDB table for tasks.
    Lambda functions for backend logic.
    API Gateway endpoints.

4. Test APIs

Use tools like Postman or curl to test the backend API endpoints.
Example: Test the Create Task API

    Open Postman and send a POST request:
        URL: https://<api-gateway-id>.execute-api.us-east-1.amazonaws.com/tasks
        Body (JSON):

{
  "title": "New Task",
  "description": "This is a new task"
}

Expected Response:

        {
          "taskId": "abc123",
          "title": "New Task",
          "description": "This is a new task",
          "status": "Pending"
        }

Example: Fetch All Tasks

    Send a GET request to /tasks and verify it returns the stored tasks.

## Deployment Summary

### Frontend

    Build the app using npm run build.
    Upload the build/ folder to the S3 bucket.
    Configure CloudFront for CDN delivery.

### Backend

    Deploy Lambda functions for CRUD operations.
    Link Lambda functions to API Gateway endpoints.
    Test API functionality using Postman or curl.


