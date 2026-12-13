# GoHomeTour — Bus Ticket Booking Web App

A web app for booking intercity bus tickets, with separate views for passengers, drivers and managers. Written in Python with an object-oriented domain model and a [FastHTML](https://fastht.ml/) + HTMX front end.

Final project for **Object-Oriented Programming**, Computer Engineering, KMITL (2nd semester, academic year 2024), built by a team of 4.

![Search results, passenger details, and booked tickets with QR codes](docs/images/screens.png)

## Features

**Passenger (Member)**
- Register and log in
- Search trips by origin, destination and date
- Book 1–4 seats in one booking, entering details for each passenger and picking each seat
- Get a ticket with a QR code
- Manage bookings: cancel a ticket, postpone it to another trip, or change passenger details

**Driver**
- See assigned trips
- Check a ticket by uploading its QR code image, decoded with `pyzbar`
- Set availability status

**Manager**
- Create routes (from stations) and schedules
- Add trips (bus + schedule + date)
- Assign available drivers to trips

## Design

The domain is modeled as classes in [`backend.py`](backend.py). A central `System` aggregates users, buses, stations, routes, schedules and trips. `Member`, `Driver` and `Manager` inherit from `User`, and `TravellingSeats` extends `Seats` to track seat status per trip. The web layer in [`app.py`](app.py) calls these objects directly.

![Class diagram](docs/images/class-diagram.png)

## My role

We were a team of 4, and I worked across the whole project:
- the OOP class design and back-end logic
- the FastHTML pages
- QR ticket generation and the driver's QR check
- the UML diagrams and the project report

## Run locally

```sh
pip install -r requirements.txt
python app.py
```

Open http://localhost:5001. The app starts with mock data and these demo accounts:

| Role | Email | Password |
|---|---|---|
| Member | `doe@example.com` | `123` |
| Driver | `cena@example.com` | `789` |
| Manager | `admin@example.com` | `321` |

To try a booking, search from **หมอชิต** to **บางปะอิน** on 2025/02/23–25.

`pyzbar` needs the ZBar library. It is bundled in the Windows wheels. On Linux run `apt install libzbar0`, and on macOS `brew install zbar`.

## Known limitations

This is a course project, not production code:
- All data is in memory and resets when the server restarts. There is no database.
- The booking flow keeps its state in module-level globals, so only one user can book at a time.
- Passwords are stored and compared in plain text.
- Images (background, seat map, payment QR) are linked from an external image host.

Next steps would be per-user sessions, a database such as SQLite with an ORM, and password hashing.
