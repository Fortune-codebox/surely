```mermaid
sequenceDiagram
    participant M as Merchant
    participant A as Your API
    participant DB as PostgreSQL
    participant G as Paystack
    participant R as Redis Queue

    M->>A: POST /payments/initiate (Idempotency-Key)
    A->>DB: Check idempotency key
    alt Key exists
        A-->>M: Return existing transaction
    else New request
        A->>DB: Create transaction (INITIATED)
        A->>G: POST /transaction/initialize
        alt Gateway responds
            G-->>A: reference + authorization_url
            A->>DB: Update to PENDING
            A->>R: Enqueue verification job (delay 30s)
            A-->>M: 201 { reference, authorization_url }
        else Gateway timeout
            A->>DB: Update to UNKNOWN
            A->>R: Enqueue verification job (delay 10s)
            A-->>M: 202 { reference, status: UNKNOWN }
        else Gateway rejects
            A->>DB: Update to FAILED
            A-->>M: 200 { reference, status: FAILED }
        end
    end
```