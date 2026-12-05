# AI log

**Tool used:** Gemini

| Lab | What I Asked | What I Accepted | What I Rejected, and Why |
| :--- | :--- | :--- | :--- |
| **Lab 1** | Helped review and refine the system overview, business rules (`BR-1`, `BR-2`), main use case `Reserve a Book`, and PlantUML diagram for `University Library Reservations`. | Accepted the concise system summary, the `Reserve a Book` main/extension flows, single active copy reservation rule, and 3-reservation reader cap. | Rejected overly formal phrasing, long actor descriptions, and an initial diagram draft that merged `Issue Book` and `Return Book` and lacked `Cancel Reservation`. |
| **Lab 2** | Helped review the 5-class domain model, `ReservationStatus` enumeration, relational ERD tables (`readers`, `librarians`, `books`, `book_copies`, `reservations`), and mapping table. | Accepted the 5 domain classes, optional `Librarian` processing link (`0..1`), matching ERD crow's-foot multiplicities, and service-level enforcement notes. | Rejected an early 4-class draft missing `Librarian` and removed identifier-like attributes (`studentCardId`, `inventoryNumber`) so the model stayed free of keys and IDs. |