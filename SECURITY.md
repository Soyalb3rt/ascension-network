<div align="center">

<img src="media/branding/ascension-banner.jpg" width="100%" alt="ASCENSION Network">

# ASCENSION // SECURITY POLICY

### NETWORK SECURITY & INFRASTRUCTURE PROTECTION

*Security is the foundation of autonomous intelligence.*

![Security](https://img.shields.io/badge/SECURITY-FIRST-B49A70?style=for-the-badge&labelColor=101014)
![Architecture](https://img.shields.io/badge/ARCHITECTURE-NON_CUSTODIAL-92949D?style=for-the-badge&labelColor=101014)
![Payments](https://img.shields.io/badge/PRODUCTION_PAYMENTS-DISABLED-651C2C?style=for-the-badge&labelColor=101014)

---

**PROTECT. VALIDATE. EVOLVE.**

</div>

## ◈ 00 // Security Philosophy

ASCENSION prioritizes user safety, infrastructure integrity, privacy, and responsible integration with decentralized technologies.

Security is a fundamental requirement throughout every stage of development.

The network is designed around the separation of user assets, application infrastructure, commercial payments, and treasury operations.

### Core Security Principles

- Non-custodial user interaction.
- Least-privilege access.
- Infrastructure isolation.
- Responsible permission management.
- Protection of sensitive information.
- Independent transaction verification.
- Economic integrity.
- Treasury segregation.
- Continuous testing and validation.
- Responsible vulnerability disclosure.

---

## ◈ 01 // Security Architecture

<div align="center">

![Layer](https://img.shields.io/badge/SECURITY-MULTI_LAYER-B49A70?style=for-the-badge&labelColor=101014)

</div>

The intended security architecture separates critical responsibilities across independent operational layers.

```mermaid
flowchart TD
    A["User Wallet"] --> B["User Transaction Authorization"]
    B --> C["Solana Blockchain"]
    C --> D["Read-Only Transaction Verification"]
    D --> E["ASCENSION Application"]
    E --> F["Discord Access and Fulfillment"]

    C --> G["ASCENSION Treasury"]
    G --> H["Permanent Liquidity"]
    G --> I["Operations"]
    G --> J["Rewards"]

    K["AgenC Agent Gateway"] --> L["Official AgenC Marketplace"]
    L --> C

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014,stroke-width:2px;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8,stroke-width:2px;
    classDef titanium fill:#92949D,stroke:#E5D6B8,color:#101014;

    class A,B,F gold;
    class C,D,E,K,L dark;
    class G,H crimson;
    class I,J titanium;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

This diagram represents the intended architecture, not a fully deployed production system.

| Security Layer | Responsibility |
| :--- | :--- |
| User Wallet | User-controlled transaction authorization |
| Blockchain | Public transaction settlement |
| Verification Engine | Payment authenticity and integrity |
| Application | Access management and digital fulfillment |
| Treasury | Project-owned asset management |
| Discord | Community and role-based permissions |
| Agent Gateway | Non-custodial marketplace interaction |

---

## ◈ 02 // Wallet Security

<div align="center">

![Custody](https://img.shields.io/badge/USER_CUSTODY-SELF_CONTROLLED-2E7D32?style=for-the-badge&labelColor=101014)

</div>

ASCENSION will never request:

- Private wallet keys.
- Seed phrases.
- Wallet recovery phrases.
- Discord account credentials.
- Unauthorized access to personal accounts.
- Remote access to personal devices.
- Wallet signatures unrelated to the requested operation.

Users retain control of their wallets until they explicitly authorize a transaction.

Completed payments transfer ownership of the corresponding payment assets to the designated project wallet.

ASCENSION does not operate a custodial user balance or withdrawal system.

### Application Restrictions

The ASCENSION bot is not intended to:

- Store user private keys.
- Sign transactions on behalf of users.
- Automatically withdraw assets from user wallets.
- Request unlimited token spending permissions.
- Manage treasury signing keys.

> [!WARNING]
> Never share your recovery phrase or private keys with anyone claiming to represent ASCENSION.

---

## ◈ 03 // AgenC Integration Security

<div align="center">

![Gateway](https://img.shields.io/badge/AGENT_GATEWAY-NON_CUSTODIAL-B49A70?style=for-the-badge&labelColor=101014)

</div>

The planned Agent Gateway is designed to simplify interaction with the AgenC ecosystem without taking custody of user funds.

ASCENSION may provide:

- Marketplace discovery.
- Agent and service directories.
- Structured task preparation.
- Task specification export.
- Public task tracking.
- Marketplace navigation.

Transaction authorization, task execution, payment, and settlement are intended to remain within supported AgenC marketplace interfaces.

ASCENSION will not request private wallet keys to facilitate marketplace operations.

The Agent Gateway is separate from ASCENSION RPG payment systems.

<div align="center">

[![Gateway](https://img.shields.io/badge/AGENT_GATEWAY-DOCUMENTATION-B49A70?style=for-the-badge&labelColor=101014)](docs/agent-gateway.md)
[![Marketplace](https://img.shields.io/badge/AGENC-MARKETPLACE-92949D?style=for-the-badge&labelColor=101014)](https://agenc.ag/browse)

</div>

---

## ◈ 04 // Payment Security

<div align="center">

![Status](https://img.shields.io/badge/PRODUCTION_PAYMENTS-DISABLED-651C2C?style=for-the-badge&labelColor=101014)

</div>

Production payment functionality remains disabled during the current development phase.

The planned economic architecture supports two distinct payment categories.

| Payment Category | Authorized Asset |
| :--- | :--- |
| Agent Initialization | Designated ALB3RT/AGENC LP tokens |
| Optional Commercial Purchases | Native SOL |

Agent initialization is intended to require a one-time payment equivalent to $50 USD in the designated LP asset.

Optional Ascension Passes, skins, cosmetics, and other commercial products will use SOL.

### Transaction Verification Requirements

Before payment activation, the verification engine must validate:

- Correct Solana network.
- Authentic transaction signature.
- Finalized transaction status.
- Successful transaction execution.
- Authorized payment asset.
- Exact LP token mint where applicable.
- Correct destination wallet or token account.
- Actual amount received.
- Verified payer identity.
- Valid payment quotation or order reference.
- Transaction and order association.
- Duplicate payment prevention.
- Payment expiration rules.
- Atomic and idempotent fulfillment.

Payment screenshots, wallet display names, token symbols, and unverified transaction links must not be accepted as independent proof of payment.

### Payment Fulfillment

```mermaid
flowchart TD
    A["Payment Request"] --> B["Validated Order"]
    B --> C["User Authorization"]
    C --> D["Blockchain Transaction"]
    D --> E["Transaction Verification"]
    E --> F{"All Security Checks Passed?"}
    F -->|Yes| G["Record Payment"]
    G --> H["Fulfill Order Once"]
    F -->|No| I["Reject or Manual Review"]

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8;
    classDef success fill:#2E7D32,stroke:#B49A70,color:#FFFFFF;

    class A,B,C,D,E dark;
    class F gold;
    class G,H success;
    class I crimson;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

Invalid, expired, incomplete, or ambiguous payments must not trigger automatic fulfillment.

Recovery and refund procedures for exceptional payment failures must be defined before production activation.

---

## ◈ 05 // LP Valuation & Market Integrity

<div align="center">

![Valuation](https://img.shields.io/badge/LP_VALUATION-DYNAMIC-B49A70?style=for-the-badge&labelColor=101014)
![Status](https://img.shields.io/badge/IMPLEMENTATION-PLANNED-92949D?style=for-the-badge&labelColor=101014)

</div>

The USD-equivalent initialization requirement introduces a need for reliable LP token valuation.

The valuation engine must be designed to account for:

- Validated ALB3RT and AGENC market prices.
- Verified liquidity pool reserves.
- Effective LP token supply.
- Token decimal precision.
- Price source reliability.
- Market liquidity conditions.
- Price freshness.
- Abnormal price deviations.
- Potential market manipulation.
- Temporary data provider failures.

### Payment Quotation Controls

- Time-limited payment quotations.
- Fixed required LP amount during a valid quotation.
- Independent price validation where reliable sources are available.
- Configurable market deviation limits.
- Minimum market liquidity requirements.
- Rejection of stale or inconsistent data.
- Automatic payment quotation suspension when valuation is unreliable.

A single wallet display price or an unverified pool interface valuation must not be treated as sufficient evidence of fair market value.

> [!IMPORTANT]
> If reliable LP valuation cannot be established, initialization payment quotations must remain unavailable.

---

## ◈ 06 // Treasury Security

<div align="center">

![Treasury](https://img.shields.io/badge/NETWORK-TREASURY-B49A70?style=for-the-badge&labelColor=101014)
![Architecture](https://img.shields.io/badge/WALLET_STRUCTURE-SEGREGATED-92949D?style=for-the-badge&labelColor=101014)

</div>

ASCENSION has designated three separate wallet functions to support operational accountability.

| Wallet | Primary Responsibility |
| :--- | :--- |
| ASCENSION // Treasury | Project liquidity, Fee Key NFTs, and revenue management |
| ASCENSION // Operations | Authorized infrastructure and development expenses |
| ASCENSION // Rewards | Funded community and gameplay reward distributions |

Wallet designation does not constitute an independent security audit.

### Required Treasury Controls

- Separation of wallet responsibilities.
- Secure offline recovery backups.
- Restricted access to signing credentials.
- Verification of destination addresses.
- Transaction authorization procedures.
- Treasury transaction records.
- Periodic balance reconciliation.
- Documented expense authorization.
- Operational reserve management.
- Defined incident response procedures.

### Planned Treasury Enhancements

- Multisignature treasury feasibility.
- Hardware wallet integration.
- Transaction approval policies.
- Spending limits.
- Independent transaction review.
- Automated read-only treasury monitoring.
- Public treasury reporting.

Treasury signing credentials must remain isolated from the Discord bot and public application infrastructure.

Public wallet addresses may be documented for transparency.

Private keys, recovery phrases, and sensitive signing configurations must never be published.

---

## ◈ 07 // Permanent Liquidity Security

<div align="center">

![Liquidity](https://img.shields.io/badge/LIQUIDITY-ALB3RT%2FAGENC-B49A70?style=for-the-badge&labelColor=101014)
![Protocol](https://img.shields.io/badge/PROTOCOL-RAYDIUM-92949D?style=for-the-badge&labelColor=101014)
![Lock](https://img.shields.io/badge/INITIAL_LOCK-COMPLETED-2E7D32?style=for-the-badge&labelColor=101014)

</div>

ASCENSION uses Raydium liquidity infrastructure as the foundation of its intended permanent liquidity strategy.

An initial partial LP position has been permanently locked through Raydium Burn & Earn.

### Permanent Liquidity Principles

- Permanently locked liquidity principal is not available for withdrawal.
- Locked principal must not be treated as spendable treasury revenue.
- Eligible trading fees may be harvested through the corresponding Fee Key NFT.
- Future initialization LP contributions are intended to be permanently locked in documented batches.
- Unlocked and permanently locked LP positions must be accounted for separately.

### Lock Authorization Requirements

Before authorizing a permanent liquidity lock:

- Verify the designated liquidity pool.
- Verify the LP token mint.
- Verify the official locking interface.
- Confirm the exact LP quantity.
- Confirm the irreversible nature of the operation.
- Verify the resulting transaction.
- Record the issued Fee Key NFT.
- Confirm Fee Key NFT ownership.

### Fee Key NFT Protection

<div align="center">

![Asset](https://img.shields.io/badge/ASSET-FEE_KEY_NFT-651C2C?style=for-the-badge&labelColor=101014)

</div>

Fee Key NFTs represent important treasury-controlled rights associated with eligible liquidity fee collection.

They must be treated as sensitive operational assets.

Required safeguards include:

- Restricted transfer authorization.
- Protection against unauthorized listing or sale.
- Protection against accidental burning.
- Verified ownership records.
- Secure wallet recovery procedures.
- Periodic ownership verification.
- Documented fee harvesting procedures.

> [!CAUTION]
> Permanent liquidity locking is irreversible. Loss or unauthorized transfer of a Fee Key NFT may compromise access to the associated fee collection rights.

Actual fee harvesting remains pending operational validation.

Permanent liquidity locking does not eliminate market, token, smart contract, or third-party protocol risks.

---

## ◈ 08 // Economic Integrity & Reward Security

<div align="center">

![Economy](https://img.shields.io/badge/ECONOMY-REVENUE_FUNDED-B49A70?style=for-the-badge&labelColor=101014)

</div>

ASCENSION intends to maintain a clear separation between permanently locked liquidity and available operating revenue.

Potential revenue sources include:

- Realized SOL commercial revenue.
- Allocated ALB3RT creator fees.
- Successfully harvested eligible liquidity trading fees.

### Reward Distribution Controls

- Rewards must be supported by available resources.
- Reward budgets must be established before distribution.
- Permanently locked liquidity principal must not fund rewards.
- Unrealized revenue must not be treated as available funds.
- Operating expenses and reserves must be accounted for.
- Duplicate reward claims must be prevented.
- Distribution records must be maintained.
- Reward eligibility must be independently verifiable.
- Distribution must be suspended when funding is insufficient.

ASCENSION does not guarantee investment returns, token appreciation, passive income, or future reward distributions.

Agent initialization is an access purchase, not an investment deposit.

Internal Network Credits are non-redeemable gameplay resources and do not represent claims against the treasury.

---

## ◈ 09 // Discord Security

<div align="center">

![Access](https://img.shields.io/badge/ACCESS-ROLE_BASED-B49A70?style=for-the-badge&labelColor=101014)

</div>

ASCENSION follows a role-based access model designed to separate community features, gameplay systems, administrative operations, and restricted infrastructure.

### Permission Principles

- Least-privilege role assignments.
- Restricted administrative commands.
- Server-side authorization checks.
- Role hierarchy validation.
- Protected administrative channels.
- Restricted access to security logs.
- Auditable moderation actions.
- Controlled role assignment.

Administrative privileges are limited to authorized personnel.

### Community Protection

Users should remain cautious of:

- Fake administrator accounts.
- Unsolicited payment requests.
- Fraudulent support messages.
- Fake marketplace links.
- Malicious wallet connection requests.
- Impersonation attempts.
- Unauthorized reward announcements.

> [!WARNING]
> An unsolicited Discord message requesting payment or wallet access must not be treated as an authorized ASCENSION operation.

---

## ◈ 10 // Application & Infrastructure Security

<div align="center">

![Infrastructure](https://img.shields.io/badge/INFRASTRUCTURE-ISOLATED-92949D?style=for-the-badge&labelColor=101014)

</div>

The application security architecture is designed to protect internal services and sensitive operational resources.

### Infrastructure Controls

- Environment-based credential management.
- Restricted filesystem permissions.
- Private application source repository.
- Separation of public documentation and private infrastructure.
- Dependency validation.
- Database integrity checks.
- Secure backup procedures.
- Application logging.
- Controlled deployment procedures.

### External Service Controls

- Input validation.
- Request timeouts.
- Rate limiting.
- Controlled retry mechanisms.
- External service failure handling.
- Validation of untrusted external data.
- Restricted execution privileges.

Sensitive application credentials and private operational configurations must not be committed to the public repository.

---

## ◈ 11 // Data Privacy

ASCENSION aims to collect only the information necessary to operate its services.

Depending on the enabled functionality, operational data may include:

- Discord user identifiers.
- Agent profiles.
- Gameplay progression.
- User-authorized public wallet addresses.
- Public blockchain transaction references.
- Payment and fulfillment records.
- Security and moderation records.

Public blockchain transactions are inherently visible through blockchain explorers.

Sensitive infrastructure, application credentials, internal configurations, and private operational data are not published in this repository.

Public development reports must be reviewed to avoid exposing sensitive information.

Data retention and deletion procedures will evolve alongside application development and applicable requirements.

---

## ◈ 12 // Incident Response

<div align="center">

![Response](https://img.shields.io/badge/INCIDENT_RESPONSE-CONTAINMENT_FIRST-651C2C?style=for-the-badge&labelColor=101014)

</div>

The intended incident response procedure prioritizes containment, investigation, and controlled recovery.

```mermaid
flowchart TD
    A["Security Incident Detected"] --> B["Assess and Contain"]
    B --> C["Suspend Affected Functionality"]
    C --> D["Preserve Relevant Evidence"]
    D --> E["Investigate Root Cause"]
    E --> F["Implement Remediation"]
    F --> G["Validate Security Controls"]
    G --> H["Controlled Service Recovery"]
    H --> I["Publish Appropriate Incident Summary"]

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8;

    class A,B,C crimson;
    class D,E,F,G dark;
    class H,I gold;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

### Payment Suspension Conditions

Payment functionality must be suspended when:

- LP valuation becomes unreliable.
- Transaction verification fails unexpectedly.
- Treasury compromise is suspected.
- Duplicate fulfillment vulnerabilities are detected.
- Critical blockchain infrastructure becomes unavailable.
- A relevant third-party protocol security incident occurs.
- A critical application vulnerability is identified.

Service recovery must follow appropriate validation.

---

## ◈ 13 // Production Activation Requirements

<div align="center">

![Status](https://img.shields.io/badge/PRODUCTION_PAYMENTS-DISABLED-651C2C?style=for-the-badge&labelColor=101014)

</div>

The following controls must be validated before public economic activation.

### Application Security

- [ ] Production integration testing.
- [ ] Discord permission validation.
- [ ] Administrative authorization testing.
- [ ] Database integrity validation.
- [ ] Credential isolation review.
- [ ] Backup and recovery validation.

### Payment Security

- [ ] LP valuation reliability.
- [ ] Market manipulation safeguards.
- [ ] Payment quotation validation.
- [ ] Wallet ownership verification.
- [ ] LP transaction verification.
- [ ] SOL transaction verification.
- [ ] Duplicate transaction prevention.
- [ ] Atomic fulfillment validation.
- [ ] Payment exception handling.

### Treasury Security

- [ ] Treasury authorization procedures.
- [ ] Signing credential isolation.
- [ ] Fee Key NFT protection procedures.
- [ ] Actual fee harvesting validation.
- [ ] Permanent liquidity batch procedures.
- [ ] Treasury accounting validation.
- [ ] Revenue allocation policy.
- [ ] Incident response readiness.

> [!IMPORTANT]
> Establishing blockchain infrastructure does not automatically establish production readiness.

Public payment activation requires successful validation of the relevant security controls.

---

## ◈ 14 // Reporting a Vulnerability

<div align="center">

![Disclosure](https://img.shields.io/badge/DISCLOSURE-RESPONSIBLE-B49A70?style=for-the-badge&labelColor=101014)

</div>

If you discover a potential security vulnerability:

1. Do not exploit the vulnerability.
2. Do not access or modify other users' information.
3. Do not publish sensitive technical details publicly.
4. Contact the project maintainer privately through the official ASCENSION Discord community.
5. Provide a clear description and relevant reproduction steps.
6. Include sanitized evidence where appropriate.

### Recommended Report Contents

| Field | Description |
| :--- | :--- |
| Summary | Description of the vulnerability |
| Component | Affected application or infrastructure |
| Impact | Potential security consequences |
| Reproduction | Safe reproduction steps |
| Evidence | Sanitized logs or screenshots |
| Mitigation | Suggested remediation, if available |

Never include private keys, passwords, seed phrases, or other sensitive credentials in a vulnerability report.

### Responsible Disclosure

ASCENSION encourages responsible disclosure and constructive security research.

Please allow reasonable time for investigation and remediation before publicly disclosing vulnerability details.

ASCENSION does not currently operate a formal bug bounty program.

---

## ◈ 15 // Third-Party Infrastructure

ASCENSION integrates or intends to integrate with external infrastructure, including:

- Solana.
- Raydium.
- AgenC.
- Discord.
- External market data providers.
- Blockchain RPC providers.

These services operate independently of ASCENSION.

Their availability, security, functionality, and operational policies are outside the direct control of the ASCENSION project.

Users should independently verify official interfaces before authorizing blockchain transactions.

---

## ◈ 16 // Development Security Status

<div align="center">

![Development](https://img.shields.io/badge/DEVELOPMENT-ACTIVE-B49A70?style=for-the-badge&labelColor=101014)
![Audit](https://img.shields.io/badge/INDEPENDENT_AUDIT-NOT_COMPLETED-92949D?style=for-the-badge&labelColor=101014)

</div>

| Security Component | Status |
| :--- | :--- |
| Development environment preparation | 🟢 Completed |
| Application infrastructure isolation | 🟢 Established |
| Local database validation | 🟢 Completed |
| Core application validation | 🟢 Locally tested |
| Discord moderation infrastructure | 🟡 In development |
| Treasury wallet designation | 🟢 Established |
| Initial permanent liquidity lock | 🟢 Completed |
| Fee Key NFT security procedures | 🟡 Pending validation |
| LP valuation engine | ⚪ Planned |
| Automated payment verification | ⚪ Planned |
| Production security validation | ⚪ Pending |
| Independent security audit | ⚪ Not completed |
| Production payments | 🔴 Disabled |

Local validation does not constitute an independent security audit or guarantee that the application is free of vulnerabilities.

Security policies and operational procedures will evolve alongside the project.

---

## ◈ 17 // Project Independence

ASCENSION is an independent community project built around the AgenC ecosystem.

This security policy applies to ASCENSION and does not represent the official security policy of AgenC, Solana, Raydium, or Discord.

Participation in ASCENSION does not constitute an investment agreement or guarantee financial returns.

---

## ◈ Related Documentation

<div align="center">

[![Overview](https://img.shields.io/badge/PROJECT-OVERVIEW-B49A70?style=for-the-badge&labelColor=101014)](README.md)
[![Roadmap](https://img.shields.io/badge/DEVELOPMENT-ROADMAP-92949D?style=for-the-badge&labelColor=101014)](ROADMAP.md)
[![Economy](https://img.shields.io/badge/SUSTAINABLE_ECONOMY-DOCUMENTATION-B49A70?style=for-the-badge&labelColor=101014)](docs/economy.md)
[![Changelog](https://img.shields.io/badge/DEVELOPMENT-CHANGELOG-651C2C?style=for-the-badge&labelColor=101014)](CHANGELOG.md)

---

### ASCENSION NETWORK

**NETWORK SECURITY COMMAND**

**SEASON 00 // AWAKENING**

*Security is the foundation of autonomous intelligence.*

![Protect](https://img.shields.io/badge/PROTECT-101014?style=for-the-badge)
![Validate](https://img.shields.io/badge/VALIDATE-651C2C?style=for-the-badge)
![Evolve](https://img.shields.io/badge/EVOLVE-B49A70?style=for-the-badge)

</div>
