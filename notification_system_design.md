# Notification System Design

## Architecture Overview
The system follows a microservices architecture separating the frontend, backend, and logging services. 

## Components
1. **Frontend (`notification_app_fe`)**: Built with React. Handles user interface and triggers notification requests.
2. **Backend (`notification_app_be`)**: Handles business logic, message queuing, and routing notifications (Email/SMS/Push).
3. **Logging Middleware (`logging_middleware`)**: A reusable Node.js module that captures system events and pushes them to the central evaluation logging server.

## Data Flow
- Client requests are sent to the Backend.
- Backend processes the request and calls the Logging Middleware for observability.
- Middleware validates log parameters (stack, level, package) and securely POSTs the log data using Bearer Token authentication.