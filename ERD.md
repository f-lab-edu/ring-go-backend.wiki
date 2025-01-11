```mermaid
erDiagram
   USER {
       bigint id PK
       varchar name
       varchar email UK
       varchar role
       varchar provider
       varchar provider_id UK
       datetime created_at
       datetime updated_at
   }

   MEETING {
       bigint id PK
       varchar name
       varchar icon
       varchar status
       bigint creator_id FK
       datetime created_at
       datetime updated_at
   }

   MEMBER {
       bigint id PK
       bigint meeting_id FK
       bigint user_id FK
       varchar role
       datetime joined_at
       datetime created_at
       datetime updated_at
   }

   ACTIVITY {
       bigint id PK
       bigint meeting_id FK
       varchar type
       bigint creator_id FK
       datetime created_at
       datetime updated_at
   }

   EXPENSE {
       bigint id PK
       bigint activity_id FK
       bigint creator_id FK
       decimal amount
       varchar category
       text description
       date expense_date
       datetime created_at
       datetime updated_at
   }

   COMMENT {
       bigint id PK
       bigint expense_id FK
       bigint writer_id FK
       text content
       datetime created_at
       datetime updated_at
   }

   REACTION {
       bigint id PK
       bigint expense_id FK
       bigint reactor_id FK
       varchar emoji
       datetime created_at
   }

   VOTE {
       bigint id PK
       bigint meeting_id FK
       bigint creator_id FK
       text content
       decimal amount
       varchar category
       varchar status
       datetime created_at
       datetime updated_at
   }

   VOTE_PARTICIPATION {
       bigint id PK
       bigint vote_id FK
       bigint voter_id FK
       boolean agree
       datetime voted_at
       datetime updated_at
   }

   TICKET {
       bigint id PK
       bigint user_id FK
       int balance
       datetime created_at
       datetime updated_at
   }

   TICKET_HISTORY {
       bigint id PK
       bigint ticket_id FK
       bigint meeting_id FK "null"
       varchar type
       int amount
       text description
       datetime created_at
   }

   EVENT {
       bigint id PK
       varchar name
       decimal price
       int required_ticket_count
       int total_item_count
       int available_item_count
       datetime start_at
       datetime end_at
       varchar status
       datetime created_at
       datetime updated_at
   }

   EVENT_PARTICIPATION {
       bigint id PK
       bigint event_id FK
       bigint user_id FK
       varchar status
       datetime created_at
       datetime updated_at
   }

   PAYMENT {
       bigint id PK
       bigint event_participation_id FK
       varchar method
       varchar status
       decimal amount
       datetime created_at
       datetime updated_at
   }

   NOTIFICATION {
       bigint id PK
       bigint receiver_id FK
       varchar type
       text message
       boolean is_read
       varchar fcm_token "null"
       json data "null"
       datetime created_at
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