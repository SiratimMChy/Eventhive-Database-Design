# EventHive - Database Design & SQL Queries

## Project Overview

EventHive is a PostgreSQL database project for an event management and ticket booking platform.  
It stores users, events, and bookings, and answers practical reporting questions such as which events have never received a booking, which tech events still have available seats, and how much revenue popular events have earned.

The project demonstrates relational database design (primary keys, foreign keys, constraints) alongside four core SQL query concepts: joins, existence checks, filtering, and grouping.

---

## Design Considerations

- The database consists of three tables: `users`, `events`, and `bookings`.
- A user can book the same event more than once, and an event can receive bookings from many users.
- Both `attendee` and `organizer` roles can book tickets, though organizers can only book events created by someone else.
- A booking stores `total_price` as a snapshot of `tickets_booked` multiplied by the ticket price at the time of booking, so later price changes do not affect earlier records.
- Event capacity (`total_seats`) must be positive, `available_seats` always stays between `0` and `total_seats`, and ticket `price` cannot be negative (stored with two decimal places).
- By business rule, a booking starts as `confirmed` (deducting `available_seats`) and can later be marked `cancelled` (restoring seats while keeping the record in the booking history).
- Passwords are stored as hashes, never as plain text.
- All three tables include `id` primary keys along with `created_at` and `updated_at` timestamp columns as part of the schema design.
- SQL keywords are written in UPPERCASE and tables use short aliases for readability.

---

## Database Tables

### Users Table
Stores registered user accounts.

Attributes:
- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at`

---

### Events Table
Stores events created by organizers.

Attributes:
- `id` (Primary Key, auto-generated)
- `title` (required, not unique because different events can share a title)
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
Stores every ticket reservation made by a user for an event.

Attributes:
- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing `events.id`)
- `attendee_id` (Foreign Key referencing `users.id`)
- `tickets_booked` (required, at least `1`)
- `total_price` (required, fixed at booking time, two decimal places)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at`

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events (Attendance) | M:N | M:N | Many users can book tickets for multiple events, and each event can have multiple users booking tickets. The `bookings` table resolves this relationship separately from the organizer relationship. |

---

## ERD

[EventHive ERD](https://drawsql.app/teams/siratim-mustakim/diagrams/eventhive-erd-siratim-mustakim)

---

## `queries.sql` Explanation

All four queries are written in [`queries.sql`](queries.sql) in order, and each is labelled with a comment.

---

### Query 1: INNER JOIN
**Requirement:**  
Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking (including cancelled ones), sorted by `booking_id` in ascending order.

**Explanation:**  
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id` using `INNER JOIN`. Because of foreign key integrity, every booking has a valid attendee and event. Both `confirmed` and `cancelled` bookings are included, and `ORDER BY b.id` returns them from lowest to highest booking ID.

---

### Query 2: NOT EXISTS
**Requirement:**  
Find events that have never received a booking, sorted by `event_id` in ascending order.

**Explanation:**  
For each event, the subquery checks `bookings` for any row referencing `e.id`. `NOT EXISTS` keeps only events with zero matching rows in `bookings`. An event whose bookings were all cancelled still has booking history, so it is excluded.

---

### Query 3: WHERE
**Requirement:**  
List `tech` events that have at least one available seat and start on or after `2027-02-01 09:00:00+06`, sorted by start time and then `event_id`.

**Explanation:**  
Three conditions are combined with `AND`: `available_seats > 0`, `category = 'tech'`, and `date >= '2027-02-01 09:00:00+06'` (inclusive of the cutoff timestamp). Results are ordered by `date` ascending, with `id` ascending as a tie-breaker.

---

### Query 4: GROUP BY and HAVING
**Requirement:**  
Report events with more than two confirmed bookings, showing event ID, title, confirmed booking count, total tickets sold, and revenue from confirmed bookings.

**Explanation:**  
`WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping. `GROUP BY e.id, e.title` groups by event ID so events with the same title stay separate. `HAVING COUNT(*) > 2` keeps only events with more than two confirmed bookings after `COUNT` and `SUM` are calculated. Results are sorted by `revenue DESC`, then `e.id` ascending.

---

## Key Features
- Clean three-table relational design with primary keys, foreign keys, and business constraints
- Price snapshot preserved in `total_price` at booking time
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`

---

## Viva Video

[EventHive Viva Video](your-viva-video-link-here) *(Ensure the Google Drive or YouTube link is set to Unlisted / Anyone with the link)*

---

## Conclusion

EventHive demonstrates how an event booking platform can be modelled with three related PostgreSQL tables and queried using joins, existence checks, filtering, and grouped aggregations.
