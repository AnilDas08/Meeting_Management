# Meeting Room Booking System

## Project Overview

The Meeting Room Booking System is a web application that allows employees to check room availability, book meeting rooms, view daily schedules, and cancel bookings.

The application includes booking validations to prevent overlapping reservations and ensure rooms are booked according to their capacity.

## Technologies Used

- **Frontend:** React.js, Vite, CSS
- **Backend:** Node.js, Express.js, TypeScript
- **Database:** PostgreSQL 16
- **Tools:** Docker, Docker Compose, Vitest

## Key Features

- View available meeting rooms and their capacity.
- Book meeting rooms based on date and time.
- Check room availability before booking.
- Prevent overlapping bookings.
- Validate meeting duration, business hours, and room capacity.
- Cancel existing bookings.
- Handle simultaneous booking requests safely.

## Project Structure

```text
Meeting_Management/
├── server/
│   ├── src/
│   ├── migrations/
│   └── tests/
├── web/
│   ├── src/
│   └── tests/
├── docker-compose.yml
└── README.md
```

## Installation & Setup

**Prerequisites:** Docker Desktop and Docker Compose.

Clone the repository:

```bash
git clone https://github.com/anilkumardas1/Meeting_Management.git
cd Meeting_Management
```

Start the application:

```bash
docker compose up --build
```

**Application URLs:**

- Frontend: http://localhost:5173
- Backend: http://localhost:4000
- API Health Check: http://localhost:4000/health

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/rooms` | Get all rooms |
| GET | `/api/bookings` | Get bookings |
| POST | `/api/bookings` | Create a booking |
| DELETE | `/api/bookings/:id` | Cancel a booking |
| GET | `/api/availability` | Check room availability |

## Testing

Backend tests:

```bash
cd server
npm install
npm test
```

Frontend tests:

```bash
cd web
npm install
npm test
```

## Future Improvements

- User authentication and authorization.
- Edit and recurring bookings.
- User-specific booking management.
- Improved logging and monitoring.

## GitHub Repository

https://github.com/anilkumardas1/Meeting_Management

**Developer:** Anil Kumar Das