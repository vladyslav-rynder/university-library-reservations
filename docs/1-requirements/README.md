# Lab 1 — Requirements

## Use case diagram

![Use case diagram](use-case-diagram.svg)

Source: [use-case-diagram.puml](use-case-diagram.puml)

| Actor | Kind | What they want from the system |
| :--- | :--- | :--- |
| **Reader** | primary, a person | Search books, reserve available copies, and cancel reservations. |
| **Librarian** | primary, a person | Confirm reservation requests, issue books, and record returns. |
| **E-mail service** | supporting, an external system | Send automated status and overdue notifications to readers. |

## Use case specification: Reserve a Book

| Field | Content |
| :--- | :--- |
| **Primary actor** | Reader |
| **Level** | user goal |
| **Precondition** | Reader is logged in. |
| **Success guarantee** | A new Reservation record is created in the `Requested` state, the book copy is marked as reserved, and a confirmation e-mail is sent. |

**Main success scenario**

1. Reader searches the catalog and selects a book with an available copy.
2. Reader submits a reservation request for the selected book copy.
3. System validates the reader's eligibility and copy availability.
4. System creates a `Reservation` in the `Requested` state and locks the copy.
5. System triggers the E-mail service to send a reservation confirmation to the Reader.

**Extensions**

- **3a.** Reader has an overdue book or already holds three active reservations: System rejects the request with an eligibility error message. The use case ends.
- **3b.** Another reader reserved the last available copy just moments earlier: System notifies the Reader that no copies are available. The use case ends.
- **5a.** E-mail service is temporarily unavailable: System keeps the `Requested` reservation and queues the e-mail for retry. The use case continues.

**Terms used above.** *Active reservation*: a reservation in state `Requested`, `Confirmed`, or `Issued`.
