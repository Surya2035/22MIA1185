# Notification System Design

## Tech Stack
- React
- TypeScript
- Material UI
- Axios

## Architecture
Frontend fetches notifications from API and displays them with:
- Sorting
- Filtering
- Pagination
- Logging middleware

## Notification Priority
Placement > Result > Event

## Features
- Protected API integration
- Logging middleware
- Responsive UI
- Material UI design
- Pagination
- Filtering

## Logging Middleware
Logs API:
POST /evaluation-service/logs

## Frontend Flow
User -> Frontend -> Notifications API
                      |
                      -> Logging Middleware