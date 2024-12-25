# Testing

Testing ensures that your Task Management Application functions correctly, meets user expectations, and remains secure and performant. In the wiki, this section should detail the types of testing implemented, tools used, and processes for validating the application.
Subsections for Testing

## 6.1 Purpose of Testing

    To validate the functionality, reliability, and performance of the application.
    To ensure compliance with security and quality standards.
    To identify and resolve defects early in the development process.

## 6.2 Types of Testing

  ###   Unit Testing
        Purpose: Test individual components or functions in isolation.
        Scope:
            React components (e.g., TaskForm.js, TaskList.js).
            Backend functions (e.g., Lambda handlers).
        Tool:
            Jest: A JavaScript testing framework.
        Example:

        import { render, screen } from '@testing-library/react';
        import TaskForm from './TaskForm';

        test('renders Add Task button', () => {
          render(<TaskForm />);
          expect(screen.getByText(/Add Task/i)).toBeInTheDocument();
        });

   ###  Integration Testing
        Purpose: Ensure multiple components work together correctly.
        Scope:
            Frontend interactions with backend APIs.
            Validation of API Gateway and Lambda integration.
        Tool:
            Supertest: For testing HTTP APIs.
            Postman: For manual API testing.
        Example:

        const request = require('supertest');
        const app = require('../app'); // Express or Lambda integration

        test('POST /tasks creates a new task', async () => {
          const response = await request(app)
            .post('/tasks')
            .send({ title: 'Test Task', description: 'Testing integration' });

          expect(response.statusCode).toBe(201);
          expect(response.body.title).toBe('Test Task');
        });

   ###  End-to-End (E2E) Testing
        Purpose: Validate the entire application workflow from the frontend to the backend.
        Scope:
            User interactions like creating, updating, and deleting tasks.
        Tool:
            Playwright or Selenium: For browser automation.
        Example:

        const { test, expect } = require('@playwright/test');

        test('user can create a task', async ({ page }) => {
          await page.goto('http://localhost:3000');
          await page.fill('input[name="taskTitle"]', 'New Task');
          await page.fill('textarea[name="taskDescription"]', 'Task Description');
          await page.click('button:has-text("Add Task")');
          expect(await page.textContent('.task-list')).toContain('New Task');
        });

    ### Performance Testing
        Purpose: Assess application responsiveness and stability under load.
        Scope:
            Backend performance (API latency, DynamoDB query performance).
            Frontend rendering times.
        Tool:
            Gatling: For load testing APIs.
            Lighthouse: For frontend performance metrics.
        Example (Gatling Scala Script):

        val scn = scenario("Load Test")
          .exec(http("Get All Tasks")
            .get("/tasks")
            .check(status.is(200)))

        setUp(scn.inject(atOnceUsers(100))).protocols(http.baseUrl("http://localhost:3000"))

  ###   Security Testing
        Purpose: Ensure the application is free from vulnerabilities.
        Scope:
            Identify vulnerabilities in the backend (e.g., Lambda).
            Validate frontend security for Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF).
        Tool:
            Snyk: Scans for known vulnerabilities in Node.js dependencies.
            OWASP ZAP: For dynamic application security testing.
        Example:
            Run Snyk:

            snyk test

   ###  Regression Testing
        Purpose: Ensure new changes do not break existing functionality.
        Scope:
            Rerun unit, integration, and E2E tests after code changes.
        Tool:
            Jenkins or GitHub Actions: Automate test execution in CI/CD pipelines.

    ### User Acceptance Testing (UAT)
        Purpose: Validate the application against business requirements.
        Scope:
            Ensure workflows (e.g., task management) meet user needs.
        Tool:
            Cucumber: Behavior-driven development (BDD) tool for defining acceptance criteria in plain language.
        Example (Gherkin Syntax):

        Feature: Task Management
          Scenario: Add a new task
            Given I am on the task form
            When I enter "Test Task" as the title
            And I click "Add Task"
            Then I should see "Test Task" in the task list

## 6.3 Testing Tools Overview
Tool	Purpose	Example Use
Jest	Unit Testing	Test React components and Node.js functions.
Playwright	E2E Testing	Automate browser-based testing.
Supertest	Integration Testing	Test backend APIs.
Postman	Manual API Testing	Test RESTful APIs manually.
Gatling	Performance Testing	Measure API latency and throughput.
Snyk	Security Scanning	Detect vulnerabilities in Node.js libraries.
Cucumber	User Acceptance Testing (UAT)	Validate features against user requirements.

## 6.4 CI/CD Integration for Testing

    Integrate testing into the CI/CD pipeline to automate the testing process:
        Use GitHub Actions or Jenkins to run unit, integration, and E2E tests on every code change.
        Example pipeline stage:

        jobs:
          test:
            runs-on: ubuntu-latest
            steps:
              - uses: actions/checkout@v2
              - name: Install dependencies
                run: npm install
              - name: Run Tests
                run: npm test

## 6.5 Metrics for Testing

    Code Coverage:
        Use Jest to generate coverage reports:

        jest --coverage

    Performance Metrics:
        Use Lighthouse to measure frontend performance.
    Test Execution Metrics:
        Track pass/fail rates, execution time, and regressions over builds.

## Sample Flow for Testing

    Development: Write code and unit tests for features.
    Integration: Test how components interact.
    E2E Testing: Automate user flows using Playwright or Selenium.
    Performance Testing: Simulate heavy loads using Gatling.
    Security Testing: Scan dependencies with Snyk and simulate attacks using OWASP ZAP.
    UAT: Validate with stakeholders using Cucumber tests.
    CI/CD Pipeline: Automate testing during builds and deployments.