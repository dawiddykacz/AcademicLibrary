## 1. PostgreSQL (Model relacyjny — ERD)

```mermaid
erDiagram
    readers ||--o{ borrowings : "wypożycza (1:N)"
    book_copies ||--o{ borrowings : "dotyczy (1:N)"
    borrowings ||--o| fines : "nalicza karę (1:0..1)"

    readers {
        VARCHAR id PK
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR email UK
    }

    book_copies {
        VARCHAR id PK
        VARCHAR publication_id
        VARCHAR inventory_number UK
        VARCHAR status "AVAILABLE | BORROWED"
        VARCHAR branch_id
    }

    borrowings {
        BIGSERIAL id PK
        VARCHAR reader_id FK
        VARCHAR book_copy_id FK
        DATE borrow_date
        DATE due_date
        DATE return_date
        VARCHAR status "ACTIVE | RETURNED | OVERDUE"
    }

    fines {
        BIGSERIAL id PK
        BIGINT borrowing_id FK, UK
        NUMERIC amount
        DATE issued_date
        DATE paid_date
        VARCHAR status "UNPAID | PAID"
    }
```

---

## 2. MongoDB (Model dokumentowy)

```mermaid
flowchart TB
    PUB["<b>Kolekcja: publications ($jsonSchema)</b><br/>──────────────────────────<br/>_id : String (np. 'PUB-1')<br/>title : String<br/>type : BOOK | ARTICLE | EBOOK | THESIS<br/>isbn : String<br/>details : Object (polimorficzny)<br/>reviews : [ { readerId, rating, content } ]"]

    EV["<b>Kolekcja: events (TTL: 90 dni)</b><br/>──────────────────────────<br/>_id : ObjectId<br/>readerId : String<br/>publicationId : String<br/>eventType : VIEW | SEARCH | BORROW<br/>timestamp : Instant<br/>metadata : Object"]

    BOOK["<b>BOOK (details)</b><br/>publisher, pages,<br/>coverType, tags[]"]
    ART["<b>ARTICLE (details)</b><br/>journal, doi,<br/>abstract, keywords[]"]
    EBOOK["<b>EBOOK (details)</b><br/>format, fileSizeMb,<br/>drmProtected, metadata{}"]
    THESIS["<b>THESIS (details)</b><br/>degree, university,<br/>supervisor, defenseYear"]

    EV -.->|"publicationId"| PUB
    PUB --> BOOK
    PUB --> ART
    PUB --> EBOOK
    PUB --> THESIS
```

---

## 3. Neo4j (Model grafowy — Property Graph)

```mermaid
flowchart LR
    subgraph Graf domenowy
        Reader(["<b>:Reader</b><br/>id (UNIQUE)<br/>name"])
        Pub(["<b>:Publication</b><br/>id (UNIQUE)<br/>title"])
        Author(["<b>:Author</b><br/>name (UNIQUE)"])

        Reader -->|"[:BORROWED {borrowDate, days}]"| Pub
        Pub -->|"[:AUTHORED_BY]"| Author
        Pub -->|"[:CITED_BY]"| Pub
    end

    subgraph Topologia filii
        B_MAIN(["<b>:Branch</b><br/>id: 'MAIN'<br/>name: 'Biblioteka Główna'"])
        B_MATH(["<b>:Branch</b><br/>id: 'MATH'<br/>name: 'Wydział Matematyki'"])
        B_CS(["<b>:Branch</b><br/>id: 'CS'<br/>name: 'Wydział Informatyki'"])
        B_ECON(["<b>:Branch</b><br/>id: 'ECON'<br/>name: 'Wydział Ekonomii'"])
        B_PHYS(["<b>:Branch</b><br/>id: 'PHYS'<br/>name: 'Wydział Fizyki'"])

        B_MAIN -->|"[:CONNECTED_TO {distanceKm: 0.8}]"| B_MATH
        B_MAIN -->|"[:CONNECTED_TO {distanceKm: 1.2}]"| B_CS
        B_CS -->|"[:CONNECTED_TO {distanceKm: 1.5}]"| B_PHYS
        B_MATH -->|"[:CONNECTED_TO {distanceKm: 2.1}]"| B_ECON
        B_PHYS -->|"[:CONNECTED_TO {distanceKm: 3.0}]"| B_ECON
    end
```