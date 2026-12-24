```mermaid
stateDiagram-v2
    [*] --> INITIATED: Merchant calls /initiate
    INITIATED --> PENDING: Gateway accepted request
    INITIATED --> FAILED: Gateway rejected immediately
    INITIATED --> UNKNOWN: Network timeout / ambiguous response

    PENDING --> CONFIRMED: Gateway verified success
    PENDING --> FAILED: Gateway verified failure
    PENDING --> UNKNOWN: Verification timed out

    UNKNOWN --> CONFIRMED: Retry worker verified success
    UNKNOWN --> FAILED: Retry worker verified failure
    UNKNOWN --> NEEDS_RECONCILIATION: Max retries exhausted

    NEEDS_RECONCILIATION --> CONFIRMED: Manual/automated reconciliation
    NEEDS_RECONCILIATION --> FAILED: Manual/automated reconciliation

    CONFIRMED --> [*]
    FAILED --> [*]
```