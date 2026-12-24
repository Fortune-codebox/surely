```mermaid
flowchart TB
    subgraph Client["Merchant Systems"]
        M1[Merchant Backend]
        M2[Merchant Dashboard]
    end

    subgraph API["Your Reconciliation API (Node.js + Express)"]
        R1[POST /payments/initiate]
        R2[GET /payments/:reference]
        R3[POST /webhooks/gateway]
        R4[GET /reconciliation/pending]
        R5[POST /reconciliation/run]
        AUTH[API Key Auth Middleware]
        IDEM[Idempotency Middleware]
        SM[State Machine Service]
        RETRY[Retry Queue Worker]
        RECON[Reconciliation Worker]
        WH[Merchant Webhook Dispatcher]
    end

    subgraph Data["Persistence"]
        PG[(PostgreSQL via Sequelize)]
        RD[(Redis - Retry Queue)]
    end

    subgraph External["Payment Gateways"]
        PS[Paystack API]
        FL[Flutterwave API]
        MOCK[Mock Gateway - Dev/Test]
    end

    M1 -->|API Key| AUTH
    M2 -->|API Key| AUTH
    AUTH --> IDEM
    IDEM --> R1
    AUTH --> R2
    AUTH --> R4
    AUTH --> R5

    PS -->|Webhook| R3
    FL -->|Webhook| R3

    R1 --> SM
    R2 --> SM
    R3 --> SM
    R5 --> RECON

    SM --> PG
    SM -->|enqueue retry| RD
    RETRY -->|poll| RD
    RETRY -->|verify| PS
    RETRY -->|verify| FL
    RETRY -->|verify| MOCK
    RECON --> PG
    RECON -->|verify| PS
    RECON -->|verify| FL

    SM -->|status change| WH
    WH -->|signed webhook| M1

    R1 -->|initiate| PS
    R1 -->|initiate| FL
    R1 -->|initiate| MOCK
```