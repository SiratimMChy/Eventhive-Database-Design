# EventHive - Database Design & SQL Queries

## Project Overview

EventHive is a PostgreSQL database designed for an event management and ticket booking platform. It keeps track of user accounts, upcoming events, and ticket bookings, and answers practical questions like which events have never been booked, which tech events still have open seats, and how much money popular events have made.

The goal of this project is to model the tables and their relationships properly with keys and constraints, and then write four SQL reports using joins, `NOT EXISTS`, filtering, and grouping.

---

## Design Considerations

- The database is split into three tables: `users`, `events`, and `bookings`.
- Users can book the same event more than once, and multiple users can book the same event.
- Both `attendee` and `organizer` accounts can book tickets, except an organizer cannot book their own event.
- Each booking saves `total_price` using the ticket price at the moment of booking (`tickets_booked * price`). That way, if an organizer changes the ticket price later, old bookings keep their original totals.
- An event must have at least 1 seat (`total_seats > 0`), `available_seats` always stays between `0` and `total_seats`, and `price` cannot be negative (kept to two decimal places).
- By business rule, every booking starts as `confirmed` (taking seats away from `available_seats`) and can later be marked `cancelled` (giving the seats back while keeping the row in booking history).
- Passwords are stored as hashes rather than plain text.
- All three tables have an `id` primary key plus `created_at` and `updated_at` timestamp columns in the schema.
- In `queries.sql`, SQL keywords are capitalized and short table aliases (`u`, `e`, `b`) are used to keep the queries easy to read.

---

## Database Tables

### Users Table
Stores registered users (both attendees and organizers).

Attributes:
- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at`

---

### Events Table
Stores events hosted by organizers.

Attributes:
- `id` (Primary Key, auto-generated)
- `title` (required, not unique since different events can have the same title)
- `description` (required)
- `category` (required)
- `date` (required, date and time with timezone)
- `location` (required)
- `total_seats` (required, greater than `0`)
- `available_seats` (required, between `0` and `total_seats`)
- `price` (required, `0` or more, two decimal places)
- `organizer_id` (Foreign Key referencing `users.id`)
- `created_at`, `updated_at`

---

### Bookings Table
Stores ticket bookings made by users for events.

Attributes:
- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing `events.id`)
- `attendee_id` (Foreign Key referencing `users.id`)
- `tickets_booked` (required, at least `1`)
- `total_price` (required, locked at booking time, two decimal places)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at`

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | An organizer can run zero or more events, and each event belongs to one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings, and each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can have zero or more bookings, and each booking is for one event. |
| Users ↔ Events (Attendance) | M:N | M:N | Many users can book tickets for multiple events, and each event can have multiple users booking tickets. The `bookings` table handles this many-to-many link separately from the organizer relationship. |

---

## ERD

[EventHive ERD](https://drawsql.app/teams/siratim-mustakim/diagrams/eventhive-erd-siratim-mustakim)

---

## `queries.sql` Explanation

All four reporting queries are in [`queries.sql`](queries.sql) in order, each marked with a comment.

---

### Query 1: INNER JOIN
**Requirement:**  
List every booking's ID, attendee name, event ID, event title, ticket count, original total price, and status (including cancelled bookings), sorted by `booking_id` in ascending order.

**Explanation:**  
I joined `bookings` with `users` on `attendee_id` and with `events` on `event_id` using `INNER JOIN`. Since foreign keys guarantee every booking points to a real user and event, nothing gets dropped. Both `confirmed` and `cancelled` rows stay in the output, and `ORDER BY b.id` sorts them from lowest to highest ID.

---

### Query 2: NOT EXISTS
**Requirement:**  
Find events that have never received a booking, sorted by `event_id` in ascending order.

**Explanation:**  
For each event, the subquery looks inside `bookings` for any row matching `e.id`. `NOT EXISTS` only keeps events where that subquery finds nothing. If an event had a booking that was later cancelled, it still has booking history, so it won't show up here.

---

### Query 3: WHERE
**Requirement:**  
Find `tech` events that still have at least one seat left and start on or after `2027-02-01 09:00:00+06`, sorted by start time and then `event_id`.

**Explanation:**  
Three conditions are checked together with `AND`: `available_seats > 0`, `category = 'tech'`, and `date >= '2027-02-01 09:00:00+06'` (so an event starting right at 09:00 is included). The rows are sorted by `date` ascending, and `id` ascending breaks any ties.

---

### Query 4: GROUP BY and HAVING
**Requirement:**  
Show events with more than two confirmed bookings, along with their ID, title, confirmed booking count, total tickets sold, and confirmed revenue.

**Explanation:**  
First, `WHERE b.status = 'confirmed'` removes cancelled bookings before any grouping happens. Then `GROUP BY e.id, e.title` groups by event ID so two events sharing a title are counted separately. After `COUNT` and `SUM` run, `HAVING COUNT(*) > 2` keeps only events with more than two confirmed bookings. Results are ordered by `revenue DESC`, then `e.id` ascending.

---

## Key Features
- Three-table PostgreSQL schema with primary keys, foreign keys, and check constraints
- Role-based booking rules (both `attendee` and `organizer` can book, while organizers cannot book their own events)
- Historical `total_price` saved at booking time so later price updates do not affect past bookings
- Cancellation tracking that restores seats and keeps booking history while excluding cancelled rows from sales reports
- Practical reporting using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`

---

## Viva Video

[EventHive Viva Video](your-viva-video-link-here) *(Make sure the Google Drive or YouTube link is set to Unlisted / Anyone with the link)*

---

## Conclusion

EventHive brings together a three-table PostgreSQL schema and practical SQL reporting in one place. From tracking seat availability and historical ticket prices to handling cancellations and revenue summaries, the design keeps the data consistent while making it straightforward to query.
