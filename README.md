# University Library Reservations

The University Library Reservations system is a web application designed to automate book and study material reservations in an academic library. It is used by university readers (students and faculty) to browse the catalog and reserve items online, as well as by librarians to verify availability, issue reserved books, and manage returns. Currently, reservations are handled manually via paper logbooks or in-person requests at the circulation desk, which frequently leads to double bookings, lost records, and unreturned overdue items. This system centralizes inventory tracking and automates status notifications so readers always know when their books are ready for pickup.

| | |
|---|---|
| **Author** | Риндер Владислав, ІПЗ-33 |
| **Roles** | Reader, Librarian |
| **Main use case** | Reserve a book (Reader submits a reservation request for an available book, Librarian approves and issues it) |
| **Entity with a life cycle** | Reservation: Requested → Confirmed → Issued → Returned or Cancelled |
| **External system** | E-mail service |

## Labs

| Lab | What is in it | Page |
|---|---|---|
| 1 — Requirements | use case diagram; the specification of one use case | [docs/1-requirements](docs/1-requirements/README.md) |
| 2 — Structure and data | class diagram; ERD; how one maps to the other | [docs/2-structure](docs/2-structure/README.md) |
| 3 — Behavior | one sequence diagram; one state machine with its state-event table | [docs/3-behavior](docs/3-behavior/README.md) |
| 4 — Architecture | C4 model: system context and container views; one decision record | [docs/4-architecture](docs/4-architecture/README.md) |
| 5 — Build and check | the code of the main use case, and the code compared with the models | [docs/5-build](docs/5-build/README.md) |

How AI was used: [docs/ai-log.md](docs/ai-log.md).

## Business rules

| # | Rule |
|---|---|
| BR-1 | A book copy can have at most one active reservation (in state Requested, Confirmed, or Issued) at a time. |
| BR-2 | A reader cannot place a new reservation if they have any overdue issued book or already hold three active reservations. |

