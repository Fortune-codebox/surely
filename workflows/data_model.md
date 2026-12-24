```mermaid
erDiagram
    MERCHANTS ||--o{ TRANSACTIONS : creates
    MERCHANTS ||--o{ WEBHOOK_DELIVERIES : receives
    TRANSACTIONS ||--o{ TRANSACTION_EVENTS : has
    TRANSACTIONS ||--o{ RETRY_ATTEMPTS : has
    TRANSACTIONS ||--o{ WEBHOOK_DELIVERIES : triggers

    MERCHANTS {
        uuid id PK
        string name
        string api_key_hash
        string webhook_url
        string webhook_secret
        timestamp created_at
    }

    TRANSACTIONS {
        uuid id PK
        uuid merchant_id FK
        string reference UK
        string idempotency_key UK
        string gateway
        string gateway_reference
        decimal amount
        string currency
        string status
        jsonb metadata
        int retry_count
        timestamp next_retry_at
        timestamp confirmed_at
        timestamp created_at
        timestamp updated_at
    }

    TRANSACTION_EVENTS {
        uuid id PK
        uuid transaction_id FK
        string from_status
        string to_status
        string source
        jsonb payload
        timestamp created_at
    }

    RETRY_ATTEMPTS {
        uuid id PK
        uuid transaction_id FK
        int attempt_number
        string outcome
        text error
        timestamp attempted_at
    }

    WEBHOOK_DELIVERIES {
        uuid id PK
        uuid merchant_id FK
        uuid transaction_id FK
        string event_type
        string status
        int attempts
        timestamp last_attempt_at
        timestamp delivered_at
    }
```