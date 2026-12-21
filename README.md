# Metro Bus Seat Reservation System

A desktop seat-reservation app for the Islamabad Metro Bus (Saddar <-> Pak Secretariat corridor), written in C++ with SFML 2.x for the GUI and plain pipe-delimited text files for storage. Built as a CS111L Object-Oriented Programming semester project.

## Features

- **Passenger portal** - register a new account, log in (Student / Standard category), and see a personalised dashboard.
- **Routes & live seat map** - browse routes with real-time free-seat counts, pick a 10x4 (40-seat) bus seat map, and see seats reserved for women/children (rows 1-2).
- **E-ticket** - boarding-pass style ticket with fare calculation (20% student discount), booking date, and one-click cancellation with an 80% refund policy.
- **My Tickets** - search and review past bookings, reopen any ticket, cancel active ones.
- **Admin panel** - KPIs, edit routes and fares, add new routes, view all bookings, and search passengers.

## Team

| Member | Role | Files |
| --- | --- | --- |
| Rehan | Lead, Core UI & History | `shared.h`, `app_state.h`, `app_ui.h`, `ui_helpers.h`, `main.cpp`, `history.h`, `history.cpp` |
| Abbas | Auth & File I/O | `auth.h`, `auth.cpp`, `passengers.txt`, `routes.txt`, `seats.txt` |
| Dar | Routes & Seat Map | `seatmap.h`, `seatmap.cpp` |
| Farwa | Ticket & Admin | `admin_ticket.h`, `admin_ticket.cpp`, `bookings.txt` |

## Project structure

```
.
├── Project1.slnx              Visual Studio solution
├── Project1/                  Source code, headers, data files and assets
│   ├── main.cpp               Entry point, event loop, screen dispatch
│   ├── app_state.h / app_ui.h Global app state and home screen
│   ├── auth.*                 Login, registration, password hashing, data loading
│   ├── seatmap.*              Route list and seat map screens
│   ├── admin_ticket.*         E-ticket screen and admin panel
│   ├── history.*              Dashboard and "My Tickets" history screen
│   ├── shared.h / ui_helpers.h Common types and custom SFML drawing helpers
│   ├── arial.ttf, bus_banner.png  Runtime assets
│   └── *.txt                  Data files (see below)
└── sfml/                      SFML 2.x headers and MSVC x64 libraries
```

## Data files

`Project1/` uses plain text files with `|` as the delimiter:

| File | Format |
| --- | --- |
| `passengers.txt` | `id\|name\|username\|passwordHash\|cnic\|category` |
| `routes.txt` | `id\|from\|to\|time\|busNo\|capacity\|fare` |
| `seats.txt` | 10 lines of 4 characters per route (`F` = free, `B` = booked) |
| `bookings.txt` | `ticketNo\|passengerId\|routeId\|seatCount\|seatLabels\|totalFare\|status\|date` |

Passwords are stored with a simple ASCII +7 hash (not real security - this is a course project). Legacy +3-shifted hashes from `users.txt` are migrated automatically on load.

## Building

### Visual Studio (Windows, x64)

1. Open `Project1.slnx` in Visual Studio (C++ desktop workload, MSVC v145 toolset / VS 2026).
2. Select `Release | x64` (or `Debug | x64`) and build.
3. Run from `Project1/` (or copy the DLLs from `sfml/lib` and the runtime files next to the exe).

SFML headers and MSVC import libraries are already bundled under `sfml/`.

### g++ (Linux / Windows MinGW, SFML 2.x, C++14 or newer)

Install SFML 2.x, then from `Project1/`:

```bash
g++ -std=c++14 -Wall -Wextra main.cpp auth.cpp seatmap.cpp admin_ticket.cpp history.cpp \
    -o metro_bus -lsfml-graphics -lsfml-window -lsfml-system
./metro_bus
```

Keep `arial.ttf`, `bus_banner.png`, `passengers.txt`, `routes.txt`, `seats.txt` and `bookings.txt` in the working directory.

## Default test accounts

| Role | Username | Password |
| --- | --- | --- |
| Passenger (Student) | `ali` | `ali123` |
| Passenger (Standard) | `sara` | `sara123` |
| Passenger (Student) | `demo` | `demo123` |
| Admin | `admin` | `admin123` |

> These are dummy accounts for testing only.
