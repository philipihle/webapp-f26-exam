# SubTask 1 – Study Room Booking Tool (ASP.NET 10.0 MVC)

ASP.NET Core 10.0 MVC web application with Entity Framework Core (SQLite), ASP.NET Core Identity (cookie authentication), and a dedicated Admin Portal.

## Requirements

- .NET 10 SDK

## Running the Application

From the `SubTask1` folder:

```bash
dotnet restore
dotnet run
```

Open `http://localhost:5010` (or `https://localhost:7194`) in the browser.

The SQLite database `StudyRoomMvc.db` is included with test data, and pending EF Core migrations are applied automatically on startup.

## Running Unit Tests

From the repository root:

```bash
dotnet test SubTask1.Tests
```

This runs the 13 backend unit tests (6 positive and 7 negative) in `SubTask1.Tests`.

## Login Information

| Role | Email | Password |
|---|---|---|
| Admin | `admin@booking.com` | `Admin1234` |
| Student | `student@booking.com` | `Test1234` |

New student accounts can be registered directly via **Register** (`/Account/Register`), which signs the user in automatically.

## Features

- **Rooms:** Browse active study rooms and filter by building, room type, amenities, and date/time availability.
- **Bookings:** Book rooms with date, time, purpose, and open/private (`JoinFlag`) toggle. Server-side domain rules enforce no overlapping bookings, max 4-hour duration, 15-minute intervals, and no bookings in the past.
- **Participants:** Join open study sessions, leave joined sessions, and allow organizers to remove participants.
- **BookingChat:** Real-time session discussion on `BookingConfirmed` with support for adding, editing, and soft-deleting (`DeletedAt`) messages.
- **Account:** Register, log in, and update email or password (`/Account/Account`).
- **Admin Portal (`/Admin`):** Dedicated admin dashboard for managing rooms (CRUD), users, roles, and booking statistics.

## Structure

```text
SubTask1/
  Controllers/   Home, Account, Rooms, Booking, Admin
  DAL/           MyDbContext, RoomRepository, BookingRepository (+ interfaces)
  Models/        Room, Booking, BookingParticipant, BookingChat
  ViewModels/    Strongly-typed ViewModels for views and forms
  Views/         Razor views and shared layout
SubTask1.Tests/
  Controllers/   Unit tests for BookingController and RoomsController
```
