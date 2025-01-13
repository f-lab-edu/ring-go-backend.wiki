```mermaid
erDiagram
    USER {
        BINARY id PK "NOT NULL"
        VARCHAR name "NOT NULL"
        VARCHAR email "NOT NULL, UK"
        VARCHAR role "NOT NULL, DEFAULT 'NORMAL'"
        VARCHAR provider "NOT NULL"
        VARCHAR provider_id "NOT NULL, UK"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    MEETING {
        BINARY id PK "NOT NULL"
        VARCHAR name "NOT NULL"
        VARCHAR icon "NOT NULL"
        VARCHAR status "NOT NULL, DEFAULT 'ACTIVE'"
        BINARY creator_id FK "NOT NULL"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    MEMBER {
        BINARY id PK "NOT NULL"
        BINARY meeting_id FK "NOT NULL"
        BINARY user_id FK "NOT NULL"
        VARCHAR role "NOT NULL, DEFAULT 'MEMBER'"
        DATETIME joined_at "NOT NULL"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    ACTIVITY {
        BINARY id PK "NOT NULL"
        BINARY meeting_id FK "NOT NULL"
        VARCHAR type "NOT NULL"
        BINARY creator_id FK "NOT NULL"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    EXPENSE {
        BINARY id PK "NOT NULL"
        BINARY activity_id FK "NOT NULL"
        BINARY creator_id FK "NOT NULL"
        DECIMAL amount "NOT NULL"
        VARCHAR category "NOT NULL"
        TEXT description
        DATE expense_date "NOT NULL"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    COMMENT {
        BINARY id PK "NOT NULL"
        BINARY expense_id FK "NOT NULL"
        BINARY writer_id FK "NOT NULL"
        TEXT content "NOT NULL"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    REACTION {
        BINARY id PK "NOT NULL"
        BINARY expense_id FK "NOT NULL"
        BINARY reactor_id FK "NOT NULL"
        VARCHAR emoji "NOT NULL"
        DATETIME created_at "NOT NULL"
    }
    VOTE {
        BINARY id PK "NOT NULL"
        BINARY meeting_id FK "NOT NULL"
        BINARY creator_id FK "NOT NULL"
        TEXT content "NOT NULL"
        DECIMAL amount "NOT NULL"
        VARCHAR category "NOT NULL"
        VARCHAR status "NOT NULL, DEFAULT 'PROGRESS'"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    VOTE_PARTICIPATION {
        BINARY id PK "NOT NULL"
        BINARY vote_id FK "NOT NULL"
        BINARY voter_id FK "NOT NULL"
        BOOLEAN agree "NOT NULL"
        DATETIME voted_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    TICKET {
        BINARY id PK "NOT NULL"
        BINARY user_id FK "NOT NULL"
        INT balance "NOT NULL, DEFAULT 0"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    TICKET_HISTORY {
        BINARY id PK "NOT NULL"
        BINARY ticket_id FK "NOT NULL"
        BINARY meeting_id FK "NOT NULL"
        VARCHAR type "NOT NULL"
        INT amount "NOT NULL"
        TEXT description
        DATETIME created_at "NOT NULL"
    }
    EVENT {
        BINARY id PK "NOT NULL"
        VARCHAR name "NOT NULL"
        DECIMAL price "NOT NULL"
        INT required_ticket_count "NOT NULL"
        INT total_item_count "NOT NULL"
        INT available_item_count "NOT NULL"
        DATETIME start_at "NOT NULL"
        DATETIME end_at "NOT NULL"
        VARCHAR status "NOT NULL, DEFAULT 'ON_SALE'"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    EVENT_PARTICIPATION {
        BINARY id PK "NOT NULL"
        BINARY event_id FK "NOT NULL"
        BINARY user_id FK "NOT NULL"
        VARCHAR status "NOT NULL"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    PAYMENT {
        BINARY id PK "NOT NULL"
        BINARY event_participation_id FK "NOT NULL"
        VARCHAR method "NOT NULL"
        VARCHAR status "NOT NULL"
        DECIMAL amount "NOT NULL"
        DATETIME created_at "NOT NULL"
        DATETIME updated_at "NOT NULL"
    }
    NOTIFICATION {
        BINARY id PK "NOT NULL"
        BINARY receiver_id FK "NOT NULL"
        VARCHAR type "NOT NULL"
        TEXT message "NOT NULL"
        BOOLEAN is_read "NOT NULL"
        VARCHAR fcm_token
        JSON data
        DATETIME created_at "NOT NULL"
    }
    USER ||--o{ MEETING : creates
    USER ||--o{ MEMBER : joins
    MEETING ||--o{ MEMBER : has
    MEETING ||--o{ ACTIVITY : has
    USER ||--o{ ACTIVITY : creates
    ACTIVITY ||--|| EXPENSE : has
    USER ||--o{ EXPENSE : creates
    EXPENSE ||--o{ COMMENT : has
    USER ||--o{ COMMENT : writes
    EXPENSE ||--o{ REACTION : has
    USER ||--o{ REACTION : reacts
    MEETING ||--o{ VOTE : has
    USER ||--o{ VOTE : creates
    VOTE ||--o{ VOTE_PARTICIPATION : has
    USER ||--o{ VOTE_PARTICIPATION : participates
    USER ||--|| TICKET : owns
    TICKET ||--o{ TICKET_HISTORY : records
    MEETING ||--o{ TICKET_HISTORY : rewards
    EVENT ||--o{ EVENT_PARTICIPATION : has
    USER ||--o{ EVENT_PARTICIPATION : applies
    EVENT_PARTICIPATION ||--|| PAYMENT : processes
    USER ||--o{ NOTIFICATION : receives
```