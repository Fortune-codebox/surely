```mermaid
sequenceDiagram
    participant G as Paystack
    participant A as Your API
    participant DB as PostgreSQL
    participant R as Redis Queue
    participant W as Retry Worker
    participant M as Merchant

    Note over G,A: Webhook arrives (may be duplicate or lost)
    G->>A: POST /webhooks/gateway (signed)
    A->>A: Verify signature
    A->>DB: Lookup transaction
    alt Already terminal
        A-->>G: 200 (ignore duplicate)
    else PENDING or UNKNOWN
        A->>G: GET /transaction/verify/:ref
        G-->>A: verified status
        A->>DB: Update to CONFIRMED or FAILED
        A->>M: POST merchant webhook (signed)
        A-->>G: 200
    end

    Note over R,W: Retry worker runs on schedule
    W->>R: Pop due jobs
    W->>DB: Load transaction
    alt Still PENDING/UNKNOWN
        W->>G: GET /transaction/verify/:ref
        G-->>W: status
        W->>DB: Update state
        W->>M: Notify if terminal
    else Max attempts reached
        W->>DB: Update to NEEDS_RECONCILIATION
        W->>M: Alert merchant
    end
```