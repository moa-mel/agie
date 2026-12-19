<div align="center">

# Agie

### Turn everyday sales into access to working capital.

![Network](https://img.shields.io/badge/Fiber-Network%20Testnet-166534)
![Blockchain](https://img.shields.io/badge/Nervos-CKB%20Testnet-15803D)
![Frontend](https://img.shields.io/badge/Frontend-Next.js%20%2F%20TypeScript-111827)
![Backend](https://img.shields.io/badge/Backend-Django%20REST-092E20)
![Status](https://img.shields.io/badge/Status-Testnet%20MVP-CA8A04)

Agie helps small merchants build a verifiable sales history, demonstrate creditworthiness and access working-capital loans repaid from future sales — using real Fiber Network testnet payments and CKB-anchored receipt commitments.

Frontend github: https://github.com/moa-mel/agie-frontend
Backend Github: https://github.com/moa-mel/agie-backend
Relayer Github: https://github.com/moa-mel/agie-relayer
Deployed Link: https://agie-frontend-5sen.onrender.com


https://github.com/user-attachments/assets/7c0d7016-5b88-4ca9-8a0c-703f12506a70



**[Hosted product (placeholder)](https://agie.example.com)** ·
**[Video demonstration (placeholder)](https://youtu.be/KYdNuCRtZEI)** ·
**[How it works](#how-agie-works)** ·
**[Technical breakdown](#technical-breakdown)** ·
**[Deployment](DEPLOYMENT.md)**

**Built for the Fiber Network Product Hackathon — Show Me the Use Case.**

</div>

---

> **Current status:** functional testnet MVP. Real local testnet payments, loan funding, automatic repayment, withdrawals, and CKB transaction commitments have been demonstrated. Hosted deployment and a recorded demonstration are pending. The demo is operator-managed, not an audited mainnet custody system.

## Project summary

Small merchants often trade consistently without building a financial history that lenders can easily evaluate. Agie bridges everyday commerce and working capital by creating customer-confirmed digital receipts, independently verifying Fiber payment settlement, anchoring receipt commitments on CKB and deriving a transparent borrowing eligibility indicator from settled sales.

A merchant can register a sale, share a receipt with a customer, build transaction history, request an inventory loan and repay it through an agreed percentage of future verified sales. Lenders can assess activity, approve financing, fund loans and withdraw retained repayments. Customers can pay or confirm receipts through a simple dashboard without having to configure a Fiber node, connect a KeyWay wallet, or authenticate through FiberPay.

Agie separates a cash receipt attestation from a genuine network payment. Only independently settled Fiber sales increase borrowing eligibility.

**The core experience:**

<div align="center">

**Record → Pay → Verify → Build credit → Fund → Repay**

</div>

### What makes Agie different?

| Capability | Agie approach |
|---|---|
| Merchant onboarding | Workspace credentials and recovery flow; no external wallet login required |
| Sale records | Cash receipts and unique Fiber invoice-bound sales |
| Payment evidence | Server-verified invoice settlement, not a customer screenshot |
| Receipt integrity | Customer-confirmed receipt with a cryptographic signature and on-chain commitment |
| Lending | Eligibility based on actual settled Fiber sales, with lender approval |
| Repayment | Agreed deductions from later settled Fiber sales, capped by outstanding principal |
| Walletless experience | Operator-provisioned, backed testnet spending allotments for customers and lenders |
| Withdrawals | Explicit, independently verified external Fiber payments |

No claim is made that the prototype score is a regulated credit rating or that Agie currently provides real-world loans.

## Target audience, market research and product-market fit

### Target audience

| User | Need | Value Agie proposes |
|---|---|---|
| Micro and small merchants | Inventory and working capital, reliable sales history | Record everyday trade and demonstrate settled payment activity |
| Customers | Simple checkout and trustworthy purchase records | Browser dashboard, Fiber payments and receipt confirmation |
| Microfinance providers, cooperatives and alternative lenders | Better evidence for small advances | Transparent merchant history, funding and repayment tracking |
| Merchant associations and POS providers | Tools that help members transact and grow | A potential distribution and integration channel |

**Proposed entry market:** Nigeria, beginning with small urban grocery retailers, market traders and neighborhood businesses with repeat inventory needs. This is a launch hypothesis, not a claim of existing customers or commercial partnerships.

### Market research

- IFC's 2026 assessment estimates a **US$4.0 trillion** formal MSME financing gap in emerging and developing economies for 2023. Its revised methodology identifies approximately **38%** of potential financing demand as unmet. This is market context, not Agie's addressable revenue. [Source: IFC, MSME Finance Gap in Emerging Markets and Developing Economies (2026)](https://www.ifc.org/content/dam/ifc/doc/2026/msme-finance-gap-in-emerging-markets-and-developing-economies.pdf#page=9).
- EFInA's 2023 Nigerian financial access survey recorded **64% formal financial inclusion** and **26% financial exclusion** among adults. These are population-level findings, not estimates of merchant demand. [Source: EFInA, Access to Financial Services in Nigeria 2023](https://efina.org.ng/wp-content/uploads/2024/03/A2F-2023-Event-Day-Presentation-Version4-1.pdf#page=14).
- Existing digital payments can document transfers, while cashbooks and receipt apps can document sales. Agie's hypothesis is that combining verified payment settlement, customer receipt confirmation and transparent repayment tracking can produce a more useful evidence trail for small working-capital advances.

### Product-market fit hypothesis

Agie targets merchants who need small, repeated inventory advances and have frequent sales but limited lender-usable records. The proposed adoption loop is simple: accept payments and issue receipts as part of normal trading, establish a history, obtain a small eligible advance, then repay through subsequent verified sales.

| Hypothesis | Validation approach |
|---|---|
| Merchants value sales records without additional paperwork | Interview 15–20 merchants, observe checkout usage and measure recurring sale recording |
| Customers accept walletless checkout | Measure first-payment completion, receipt confirmations and drop-off |
| Lenders find the evidence useful | Invite 3–5 potential lending partners to evaluate demo merchant statements and simulated decisions |
| Revenue-linked repayment fits trading patterns | Test with approved testnet loans, track repayment speed and exceptions; validate with regulated partners before real lending |
| Users return after receiving an advance | Measure weekly active merchants, repeated verified payments and repeat requests |

The MVP demonstrates **technical feasibility**, not proven product-market fit. Interviews, pilots, retention and willingness-to-pay data remain to be collected.

### User acquisition strategy

1. **Merchant-first pilot:** onboard a small cohort through local market associations, retailer networks and merchant communities.
2. **Customer-led distribution:** every shareable receipt link introduces the customer to the checkout and receipt experience.
3. **Lender partnerships:** invite cooperatives, microfinance institutions and fintech providers to evaluate merchant records and repayment tooling.
4. **Ecosystem distribution:** demonstrate the end-to-end Fiber use case to Nervos developers and integrate with wallet/POS partners when appropriate.
5. **Retention:** merchant statements, better sales visibility and repeat working-capital eligibility create reasons to return.

Initial metrics are proposed targets, not existing results: 20 pilot merchants, at least 100 confirmed test transactions, 3 lender discovery conversations, tracked 30-day merchant retention, payment completion rate and time to repayment verification.

## Team

**Team name:** Agie

| Member | Role |
|---|---|
| [Olaitan Akano](https://github.com/moa-mel) | Project developer — product, full-stack engineering, Fiber/CKB integration and deployment |

Team name and member list are proposed for submission; update if there are additional contributors or different official roles.

## Hosted product interface

| Resource | Link |
|---|---|
| Hosted Agie application | [https://agie.example.com](https://agie.example.com) — **placeholder, not deployed yet** |
| Frontend source | [moa-mel/agie-frontend](https://github.com/moa-mel/agie-frontend) |
| Backend source | [moa-mel/agie-backend](https://github.com/moa-mel/agie-backend) |
| CKB relayer | `relayer/` in the proposed unified Agie repository (Phase 3 service) |
| Deployment instructions | [DEPLOYMENT.md](DEPLOYMENT.md) |

Replace the hosted URL above and in the header with the actual public HTTPS demo URL after deployment. For local development, open [http://localhost:3000](http://localhost:3000).

### Product surfaces

| Interface | Route |
|---|---|
| Landing and product explanation | `/`, `/how-it-works` |
| Workspace setup and recovery | `/onboard`, `/recovery` |
| Merchant dashboard and sales | `/dashboard`, `/dashboard/sell` |
| Customer purchase dashboard | `/customer` |
| Shareable receipt | `/receipt/[id]` |
| Merchant public activity | `/m/[id]` |
| Working capital | `/dashboard/capital` |
| Funds and transfers | `/dashboard/funds` |
| Statements | `/dashboard/statements` |
| Lender discovery | `/lenders`, `/merchants` |

## Video demonstration

**[Watch the Agie demonstration on YouTube (placeholder)](https://www.youtube.com/watch?v=DEMO_VIDEO_ID)**

This is a placeholder video URL. Replace `DEMO_VIDEO_ID` with the actual upload ID after recording; the link does not represent an existing Agie video.

Suggested 3–5 minute walkthrough:

1. Show the merchant, customer and lender workspaces.
2. Record a Fiber sale and pay from the managed customer balance.
3. Show the independently verified receiver status, confirm the receipt and show its CKB commitment and transaction hash.
4. Request working capital, approve and fund it from the lender role, then receive internal merchant credit.
5. Record subsequent sales and show the automatic repayments and loan closure.
6. Withdraw merchant funds and lender repayments to fresh receiving invoices; show network-verified statuses.

---

## How Agie works

### 1. Merchant, customer and lender flow

```mermaid
flowchart TD
    START["Create Agie workspace"] --> ROLE{"Choose role"}
    ROLE -->|Merchant| M["Record sale and amount"]
    ROLE -->|Customer| C["Open purchase receipt"]
    ROLE -->|Lender| L["Review merchant activity"]
    M --> METHOD{"Payment method"}
    METHOD -->|Cash| CASH["Record cash receipt"]
    METHOD -->|Fiber| INV["Create unique Fiber invoice"]
    INV --> C
    CASH --> SIGN["Customer confirms receipt"]
    C --> PAY["Pay using managed balance<br/>or external Fiber wallet"]
    PAY --> VERIFY{"Receiver settlement verified?"}
    VERIFY -->|No| WAIT["Await settlement or investigate"]
    WAIT --> VERIFY
    VERIFY -->|Yes| SIGN
    SIGN --> ANCHOR["Relayer submits commitment to CKB"]
    ANCHOR --> COMMIT{"CKB commitment verified?"}
    COMMIT -->|No| PENDING["Keep anchor pending"]
    PENDING --> COMMIT
    COMMIT -->|Yes| HISTORY["Display confirmed receipt and history"]
    VERIFY -->|Settled Fiber only| ELIG["Update borrowing eligibility"]
    HISTORY --> L
    ELIG --> REQ["Merchant requests financing"]
    REQ --> L
    L --> APPROVE{"Approve eligible request?"}
    APPROVE -->|No| STOP["Do not fund"]
    APPROVE -->|Yes| FUND["Lender pays deposit invoice"]
    FUND --> DEPOSIT{"Deposit verified?"}
    DEPOSIT -->|No| FUNDWAIT["Remain deposit pending"]
    FUNDWAIT --> DEPOSIT
    DEPOSIT -->|Yes| ACTIVE["Disburse merchant credit or Fiber payment<br/>and activate loan"]
    ACTIVE --> NEXT["Subsequent verified Fiber sale"]
    NEXT --> SPLIT["Retain agreed repayment share<br/>Credit remainder to merchant"]
    SPLIT --> OUT{"Outstanding principal > 0?"}
    OUT -->|Yes| NEXT
    OUT -->|No| CLOSED["Loan fully repaid"]
    CLOSED --> WD["Lender can withdraw retained balance"]
    SPLIT --> MW["Merchant can withdraw available balance"]
```

Cash confirmations and on-chain anchors strengthen the receipt history, but they do not increase the Fiber borrowing cap. The workflow can update eligibility after network settlement even before receipt anchoring finishes.

### 2. Example: sale-to-credit lifecycle

<details>
<summary>View tested working-capital example</summary>

| Event | Observed demo result |
|---|---:|
| Initial verified Fiber sale | 30 CKB |
| Eligible loan funded | 5 CKB |
| Principal retained from the 7 CKB sale | 0.7 CKB |
| Remaining principal retained from a 43 CKB sale | 4.3 CKB |
| Total principal repaid | 5 CKB |
| Outstanding principal | 0 CKB |
| Merchant withdrawal | 5 CKB, verified paid |
| Lender repayment withdrawal | 1 CKB, verified paid |

These amounts represent CKB testnet transactions and testnet ledger allocations. The example has no implied real-money returns.

</details>

## Technical breakdown

### System design

```mermaid
flowchart LR
    subgraph CLIENT["User interfaces"]
        MERCHANT["Merchant dashboard"]
        CUSTOMER["Customer dashboard"]
        LENDER["Lender dashboard"]
    end
    subgraph EDGE["HTTPS and application"]
        PROXY["Caddy reverse proxy<br/>Proposed VPS deployment"]
        WEB["Next.js / TypeScript / Tailwind"]
        API["Django REST API<br/>Authorization and business rules"]
    end
    subgraph DATA["Persistent data"]
        PG[("PostgreSQL<br/>Workspaces, sales, loans<br/>ledger postings and outbox")]
        SQL[("Relayer SQLite<br/>Signed tx and idempotency")]
    end
    subgraph JOBS["Private background processing"]
        WORKER["Single Django worker<br/>Settlement and anchoring"]
        RELAYER["CCC transaction relayer<br/>Server-side CKB signing"]
    end
    subgraph FIBER["Fiber testnet"]
        PAYER["Dedicated managed payer<br/>Private RPC :8237"]
        OP["Operator receiving node<br/>Private RPC :8227"]
        EXT["External Fiber wallet"]
        PAYER <-->|"Funded channel"| OP
        EXT <-->|"Invoices and authorized payouts"| OP
    end
    CKB["Nervos CKB testnet RPC"]

    MERCHANT --> PROXY
    CUSTOMER --> PROXY
    LENDER --> PROXY
    PROXY -->|"Page requests"| WEB
    PROXY -->|"/api/*"| API
    WEB -.->|"Browser requests via same origin"| PROXY
    API --> PG
    API -->|"Create / inspect invoice"| OP
    WORKER --> PG
    WORKER -->|"Send and reconcile payer session"| PAYER
    WORKER -->|"Verify invoice and reconcile transfer"| OP
    WORKER -->|"Authenticated anchor request"| RELAYER
    RELAYER --> SQL
    RELAYER -->|"Sign and broadcast CKB tx"| CKB
    WORKER -->|"Independently check commitment"| CKB
```

The local application already uses the private nodes, PostgreSQL, combined worker and relayer. The Caddy/HTTPS edge is the **proposed hosting layout**, not a claim that the public deployment already exists.

### How Fiber is used

Fiber is the payment rail powering the actual commercial and lending workflows. Agie uses self-hosted Fiber Network Nodes directly through private JSON-RPC instead of requiring users to authenticate to a third-party wallet service.

| Flow | Fiber operation and application responsibility |
|---|---|
| Sales invoice | `new_invoice` on the operator node creates a testnet invoice. Agie ties its hash, amount and receiver identity to the merchant sale. |
| Customer payment | The worker reserves the authorized managed allotment, previews the route and invokes `send_payment` on the distinct funded payer node. |
| Sale verification | `get_invoice` on the operator node independently confirms the exact invoice has been paid. Managed payments also reconcile the payer's `get_payment` result. |
| Lender funding | An approved loan receives a unique operator invoice. Funding can come from a managed lender allotment or an external wallet. The deposit is reconciled before activation or disbursement. |
| Repayment | Independently settled sales trigger ledger deductions according to the borrower-approved mandate. No separate customer payment for principal allocation is required. |
| Withdrawals/disbursements | The operator pays validated external receiving invoices and reconciles outgoing payment status via `get_payment`. |
| Operations | `node_info`, `list_channels` and `list_peers` support node identity, connectivity and liquidity checks. |

Fiber invoices are denominated in integer shannons (100,000,000 shannons = 1 CKB). A funded, usable payment channel and sufficient directional liquidity are prerequisites. A successful HTTP response or submitted payment attempt is not treated as settled.

### Sequence diagram — managed purchase

```mermaid
sequenceDiagram
    actor M as Merchant
    actor C as Customer
    participant A as Django API
    participant D as PostgreSQL
    participant W as Django worker
    participant P as Managed payer FNN
    participant O as Operator FNN
    participant R as CCC relayer
    participant K as CKB testnet

    M->>A: Create sale and request invoice
    A->>O: new_invoice (amount, description)
    O-->>A: Invoice and payment hash
    A->>D: Save sale, exact invoice and merchant ID
    A-->>M: Shareable receipt URL
    M-->>C: Share receipt
    C->>A: Authorize managed payment
    A->>D: Reserve backed spending and queue job
    A-->>C: Reserved / queued

    W->>D: Claim job
    W->>P: Route preview, then send_payment
    P->>O: Fiber channel payment
    W->>P: get_payment (hash)
    W->>O: get_invoice (same hash)
    alt Both node results verified
        W->>D: Settle managed job and record sale
        W->>D: Allocate repayment if applicable
        C->>A: Confirm receipt with P-256 signature
        A->>D: Save signature and anchor commitment
        W->>R: POST /v1/anchors (sale ID, commitment)
        R->>R: Persist signed transaction before broadcast
        R->>K: Submit signed CKB transaction
        W->>K: get_transaction (hash)
        K-->>W: Committed transaction and outputs_data
        W->>D: Verify exact commitment and mark anchored
    else Pending or uncertain
        W->>D: Preserve state; reconcile without duplicate send
    end
```

### Receipt verification on CKB

Receipt confirmation is separate from payment verification. The browser uses a P-256 key to sign the receipt data. The backend constructs a 32-byte commitment that binds the receipt commitment, customer key and signature, and Fiber payment hash (or the cash marker).

An authenticated private relayer uses the CCC SDK to construct and sign a normal CKB testnet transaction with that commitment in `outputs_data`. It stores the signed transaction bytes and sale identifier before broadcast so an interrupted retry cannot generate a second transaction for the same receipt. Django independently calls `get_transaction` and accepts the anchor only if committed and containing the expected commitment.

The CKB transaction demonstrates that a commitment existed on-chain. It is not independent evidence of a customer's real-world identity or the accuracy of a cash sale.

### Credit and repayments

The current code uses an explainable prototype score (300–850), with capped contributions from anchored cash and Fiber receipts, customer keys and trading days. The borrowing cap is separate:

```text
Base borrowing limit = min(total independently settled Fiber sales / 3,
                           10 CKB testnet cap)
Remaining eligibility = base borrowing limit minus applicable loan exposure
```

This is a deterministic demo rule, not a predictive credit model or regulated score. Cash receipts cannot increase the borrowing cap.

When a later Fiber sale settles, the agreed portion of its amount (10% in the tested example) is allocated to outstanding principal, limited to what remains owed. The rest increases the merchant's available clearing balance. Retained repayments become distinct lender allocations. Withdrawals require explicit requests and fresh valid recipient invoices; the system does not automatically move money to every lender wallet after each sale.

### Automatic background jobs

```mermaid
flowchart TD
    S["One supervised receipt worker"] --> A["process_managed_payments"]
    A --> B["reconcile_fiber"]
    B --> C["reconcile_loan_deposits"]
    C --> D["process_fiber_transfers"]
    D --> E["check_ckb_anchors"]
    E --> F["submit_ckb_anchors"]
    F --> G["Sleep 15 seconds after cycle"]
    G --> A
```

| Command | Responsibility |
|---|---|
| `process_managed_payments` | Dispatch/reconcile authorized purchases and lender deposits |
| `reconcile_fiber` | Verify incoming sale settlement and allocate repayments |
| `reconcile_loan_deposits` | Independently verify lender deposits |
| `process_fiber_transfers` | Dispatch/reconcile authorized disbursements and withdrawals |
| `check_ckb_anchors` | Verify committed CKB transactions and exact receipt commitments |
| `submit_ckb_anchors` | Submit eligible signed receipts to relayer |

The relayer runs its own reconciliation loop. The proposed Linux deployment supervises these processes with systemd, starts services automatically after reboot, and periodically reconnects the two pinned Fiber nodes if disconnected. It does not automatically grant customer funds, approve loans or refill channels. Only one worker instance should process this ledger.

### Technology stack

| Layer | Technology |
|---|---|
| User interface | Next.js, React, TypeScript, Tailwind CSS |
| Receipts | Browser Web Crypto P-256 signatures, QR/shareable links |
| API | Python, Django REST Framework |
| Database | PostgreSQL |
| Payments | Fiber Network Node JSON-RPC, CKB testnet channels |
| Blockchain anchoring | CCC SDK, Node.js 24+, CKB RPC |
| Durable relayer store | SQLite signed-transaction state |
| Hosted services | Proposed Ubuntu VPS, Caddy, Gunicorn, systemd |

## Testnet evidence

These results were observed during local testing on actual Fiber and CKB testnet infrastructure.

| Evidence | State |
|---|---|
| Managed 30 CKB sale | Both-node payment and receiver settlement verified |
| Second 7 CKB sale | Verified; 0.7 CKB retained as repayment |
| Final 43 CKB sale | Verified; remaining 4.3 CKB principal retained |
| 5 CKB working-capital loan | Active, then fully repaid |
| 5 CKB merchant withdrawal | Verified paid |
| 1 CKB lender withdrawal | Verified paid |
| CKB receipt anchoring | Two relayer records committed; one transaction independently shown via CKB RPC with the commitment in output data |

<details>
<summary>Public transaction and payment references</summary>

- CKB anchor transaction: `0xce50f8aa375cb473336c7164b7b40dbbdc756ad8469f12fab33504a3b2c39847`
- Second verified sale Fiber payment hash: `0x8ac96ca29358c89f891b1843c7543fa2f12396cf2c1244126101985b082ee4d1`
- Merchant withdrawal payment hash: `0x5834ba05e3eda9dade39c49545612c73967eea201d40b7d62987671d21eea9c9`
- Lender repayment withdrawal payment hash: `0x0e98ed33facbd0e49060bdcb9a83caf00fcc17911221550bcb5ba176ed0d0d9e`

Fiber payments are off-chain and should be checked on the relevant Fiber nodes, not by looking up their payment hashes as CKB transaction hashes. Testnet node operators can query their own payment/session data. No private keys or recovery credentials are published here.

To independently inspect the example CKB anchor:

```bash
curl -sS https://testnet.ckbapp.dev/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"get_transaction","params":["0xce50f8aa375cb473336c7164b7b40dbbdc756ad8469f12fab33504a3b2c39847"]}' \
  | python3 -m json.tool
```

Compare `tx_status.status` and `transaction.outputs_data` with the receipt displayed by Agie. RPC availability may change.

</details>

### What is real vs. planned?

| Feature | Status |
|---|---|
| Workspace onboarding and recovery | Implemented |
| Merchant sales and customer receipt confirmation | Implemented |
| Merchant-associated Fiber invoices | Live testnet verified |
| Managed payer, receiver verification and deposit funding | Live testnet verified |
| 5 CKB loan, automatic retained repayments and closure | Live testnet verified |
| Merchant and lender withdrawals | Live testnet verified |
| CCC CKB transaction construction and broadcast | Live testnet committed |
| Independent verification of every receipt in Django | Must complete hosted acceptance checks |
| Unified hosted deployment | Planned; deployment templates prepared, not VPS-tested |
| Real-money lending, independent custody and regulated underwriting | Not implemented |
| Merchant pilot and proven product-market fit | Not established |

## Repository layout

Proposed unified repository:

```text
agie/
├── frontend/               # Next.js dashboards and public receipts
├── backend/                # Django API, ledger, migrations and worker
├── relayer/                # CCC CKB transaction signing service
├── deploy/                 # systemd, Caddy and env templates
├── README.md
└── DEPLOYMENT.md
```

The existing separate source repositories remain available at [agie-frontend](https://github.com/moa-mel/agie-frontend) and [agie-backend](https://github.com/moa-mel/agie-backend). The relayer is included in the Phase 3 implementation. Assemble the three components using the deployment guide; the new unified repository has not yet been created.

## Run locally

Prerequisites: Python 3.11+, Node.js 24+, PostgreSQL, dedicated funded Fiber testnet operator and payer nodes, and a funded testnet CKB signer. Configure private environment variables using the examples in [DEPLOYMENT.md](DEPLOYMENT.md). Use `DJANGO_SETTINGS_MODULE=settings` for local development.

**Backend**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

**Relayer** (separate terminal)

```bash
cd relayer
npm ci
npm start
```

**Worker** (separate backend terminal, once nodes and relayer are configured)

```bash
python manage.py run_receipt_worker --interval 15
```

**Frontend**

```bash
cd frontend
npm ci
npm run dev
```

Open [http://localhost:3000/onboard](http://localhost:3000/onboard). Use different browser profiles for each role. The managed spending balance starts at zero; an operator must provision a backed testnet allotment after channel liquidity checks.

### Tests and operational checks

Run tests against a disposable test PostgreSQL database, never the active financial ledger:

```bash
# Backend
python manage.py test --keepdb

# Frontend
npm run typecheck
npm run build

# Relayer
npm test
```

Current operations:

```bash
python manage.py audit_fiber_ledger
python manage.py audit_managed_payer
python manage.py check_ckb_anchors
```

See [DEPLOYMENT.md](DEPLOYMENT.md) for a persistent VPS, one HTTPS domain, private RPC services, backups, monitoring, and automatic worker startup. Do not run a second settlement worker or copy node keys into concurrently active instances.

## Go-to-market strategy and future roadmap

### Launch strategy

| Stage | Objective | Planned action |
|---|---|---|
| 1 — Hackathon MVP | Demonstrate the full product lifecycle | Host a restricted testnet demo, publish video and verify all receipt anchors |
| 2 — Discovery | Validate problem and workflow | Merchant and lender interviews; usability tests with testnet balances |
| 3 — Controlled pilot | Assess adoption and retention | Recruit an initial merchant cohort through market associations, test reliable receipt sharing and repayment reporting |
| 4 — Partner integration | Validate lending and distribution economics | Work with qualified payment/POS and regulated lending partners |
| 5 — Broader access | Scale responsibly | Launch only after security review, compliance assessment, independently monitored reserves and appropriate custody arrangements |

### Proposed business model

- Merchant analytics and reporting tools, using a free basic tier and optional paid business services.
- Lender software and reporting integrations via appropriate partner agreements.
- Potential payment or financing service revenue where permitted and supported by actual usage, economics and regulation.

These are monetization hypotheses, not existing revenue or promised loan returns.

### Technical roadmap

- **Immediately:** unify repositories, deploy hosted demo, add explorer links and production-quality monitoring, verify restart/reconciliation behavior.
- **Next:** improve mobile and offline-tolerant merchant workflows, simplify CKB/Fiber status labels, introduce better data export and receipts.
- **Pilot:** add privacy-aware identity and anti-fraud controls, rate limiting, channel liquidity monitoring, service quotas and recovery drills.
- **Later:** explore non-custodial user-controlled wallet options, regulated lender integrations, portable credit data, risk models validated with real user research, and appropriately designed asset-denominated payment support.
- **Before mainnet:** independent security and economic review, regulated partner/compliance work, independent reserve verification, robust key custody and operational safeguards.

## Security and limitations

- Agie is an operator-managed testnet clearing platform, not decentralized escrow. User balances are accounting liabilities, not independently held wallets.
- Managed payments are restricted to server-approved spending destinations and backed allotments. Real network settlement is checked rather than trusting browser claims.
- Unknown outcomes remain unresolved until reconciled; no blind resends or simulated success.
- CKB anchor signing uses a dedicated server-side key. Private keys, RPC URLs/tokens and recovery codes must never be committed to GitHub.
- A 32-byte CKB commitment proves inclusion, not factual correctness, verified identity, or sufficient custody reserves.
- Channel funding, liquidity, testnet RPC availability and operator uptime remain dependencies.
- The public demo must be access-limited until appropriate abuse prevention and signer-spend controls are in place. Do not handle real money.

## Resources

- [Fiber Network](https://github.com/nervosnetwork/fiber)
- [Nervos CKB](https://github.com/nervosnetwork/ckb)
- [CCC SDK](https://github.com/ckb-ecofund/ccc)
- [Fiber Network Product Hackathon](https://talk.nervos.org/t/show-me-the-use-case-fiber-network-product-hackathon-announcement/11371)
- [IFC MSME Finance Gap](https://www.ifc.org/content/dam/ifc/doc/2026/msme-finance-gap-in-emerging-markets-and-developing-economies.pdf)
- [EFInA Access to Financial Services in Nigeria 2023](https://efina.org.ng/wp-content/uploads/2024/03/A2F-2023-Event-Day-Presentation-Version4-1.pdf)

---

<div align="center">

**Agie — Every sale becomes credit.**

From daily trade to verifiable records and working capital, powered by Fiber and CKB.

</div>
