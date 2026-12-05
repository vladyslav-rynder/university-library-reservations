# Lab 2 — Structure and data

## Class diagram (domain model)

```mermaid
classDiagram
    direction LR
    class Reader {
        fullName
        email
        faculty
    }
    class Librarian {
        fullName
        email
        deskLocation
    }
    class Book {
        title
        author
        publicationYear
    }
    class BookCopy {
        shelfLocation
        condition
    }
    class Reservation {
        requestedAt
        dueDate
        status : ReservationStatus
    }
    class ReservationStatus {
        <<enumeration>>
        Requested
        Confirmed
        Issued
        Returned
        Cancelled
        Expired
    }
    Reader "1" -- "0..*" Reservation : places
    Librarian "0..1" -- "0..*" Reservation : processes
    Book "1" -- "0..*" BookCopy : has
    BookCopy "1" -- "0..*" Reservation : is reserved in
    Reservation ..> ReservationStatus
```

How to read it:
- A Reader places zero or more Reservations; each Reservation is placed by exactly one Reader.
- A Librarian processes zero or more Reservations; each Reservation is processed by zero or one Librarian.
- A Book has zero or more physical BookCopies; each BookCopy is a copy of exactly one Book.
- A BookCopy is reserved in zero or more Reservations; each Reservation is for exactly one BookCopy.

A rule that the diagram cannot show: A BookCopy can have at most one active Reservation (in status Requested, Confirmed, or Issued) at a time (BR-1), and a Reader cannot place a new Reservation while holding three active reservations or having any overdue book (BR-2).

## ERD

```mermaid
erDiagram
    readers ||--o{ reservations : places
    librarians |o--o{ reservations : processes
    books ||--o{ book_copies : has
    book_copies ||--o{ reservations : is_reserved_in

    readers {
        integer id PK
        text full_name
        text email
        text faculty
    }
    librarians {
        integer id PK
        text full_name
        text email
        text desk_location
    }
    books {
        integer id PK
        text title
        text author
        integer publication_year
    }
    book_copies {
        integer id PK
        integer book_id FK
        text shelf_location
        text condition
    }
    reservations {
        integer id PK
        integer reader_id FK
        integer librarian_id FK
        integer book_copy_id FK
        timestamp requested_at
        date due_date
        text status
    }
```

## From the class diagram to the ERD

| In the class diagram | In the ERD | Rule used |
| :--- | :--- | :--- |
| class `Reader` | table `readers` | a class becomes a table; its name is plural and lower-case |
| `Reader "1" -- "0..*" Reservation` | `reservations.reader_id` FK | one-to-many: the foreign key is on the "many" side |
| `Librarian "0..1" -- "0..*" Reservation` | `reservations.librarian_id` FK (nullable) | optional one-to-many: nullable foreign key is on the "many" side |
| `Book "1" -- "0..*" BookCopy` | `book_copies.book_id` FK | one-to-many: the foreign key is on the "many" side |
| `BookCopy "1" -- "0..*" Reservation` | `reservations.book_copy_id` FK | one-to-many: the foreign key is on the "many" side |
| `ReservationStatus` (`<<enumeration>>`) | `reservations.status` (`text`) | enumeration is stored as a text column |
| camelCase attribute (e.g. `fullName`, `dueDate`) | snake_case column (`full_name`, `due_date`) | attributes become columns; names are converted to lower snake_case |

**A rule the ERD cannot express — and where it will be enforced:**

- A `BookCopy` can have at most one active `Reservation` (`Requested`, `Confirmed`, or `Issued`) at a time, and a `Reader` cannot place a new reservation while having an overdue book or three active reservations. Foreign keys cannot enforce conditional uniqueness by status or per-reader limits, so this will be checked in the application's reservation service before creating a record (and backed by a partial unique index on `reservations(book_copy_id)` for active statuses).