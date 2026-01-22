```mermaid
erDiagram

    EXPENSES ||--o{ FIXED_COST_RULES : "category_id"

    EXPENSES {
        bigint id PK
        date   transaction_date
        int    amount
        bigint category_id FK
        text   memo
        datetime created_at
        datetime updated_at
    }

    CATEGORIES ||--o{ EXPENSES : "id"
    CATEGORIES ||--o{ FIXED_COST_RULES : "id"

    CATEGORIES {
        bigint id PK
        varchar name
        datetime created_at
        datetime updated_at
    }

    FIXED_COST_RULES {
        bigint id PK
        bigint category_id FK
        int    classification  "0:変動費 / 1:固定費"
        int    withdrawal_day
        text   note
        datetime created_at
        datetime updated_at
    }
