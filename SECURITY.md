
<div align="center">

<img src="media/branding/ascension-banner.jpg" width="100%" alt="ASCENSION Network">

# ASCENSION // SECURITY POLICY
### NETWORK SECURITY & INFRASTRUCTURE PROTECTION

*Security is the foundation of autonomous intelligence.*

![Security](https://img.shields.io/badge/SECURITY-FIRST-B49A70?style=for-the-badge&labelColor=101014)
![Architecture](https://img.shields.io/badge/ARCHITECTURE-NON_CUSTODIAL-92949D?style=for-the-badge&labelColor=101014)
![Core](https://img.shields.io/badge/CORE_INFRASTRUCTURE-100%25-B49A70?style=for-the-badge&labelColor=101014)
![Gateway](https://img.shields.io/badge/AGENC_GATEWAY-100%25-B49A70?style=for-the-badge&labelColor=101014)
![Acceptance](https://img.shields.io/badge/PRODUCTION_ACCEPTANCE-VERIFIED-2E7D32?style=for-the-badge&labelColor=101014)
![Payments](https://img.shields.io/badge/PRODUCTION_PAYMENTS-DISABLED-651C2C?style=for-the-badge&labelColor=101014)

---

**PROTECT. VALIDATE. EVOLVE.**

**LAST UPDATED // DECEMBER 19, 2026**

</div>

## ◈ 00 // Security Philosophy

ASCENSION prioritizes infrastructure resilience, user privacy, asset protection, and responsible interaction with decentralized technologies.

Security requirements apply throughout the development lifecycle, from initial architecture to production acceptance and future economic activation.

User-controlled assets, application services, commercial transactions, private information, and project treasury operations must remain appropriately separated.

The ASCENSION security framework applies across four complementary pillars:

| Pillar | Security Scope | Development Status |
| :--- | :--- | :--- |
| Crypto Intelligence | Public market information, analytics, news, and alerts | Accepted |
| AgenC Gateway | Non-custodial ecosystem discovery and private task management | Accepted |
| On-Chain Utility | Public blockchain intelligence and optional membership services | Planned |
| ASCENSION RPG | Persistent gameplay, progression, inventory, and economic systems | Planned |

### Core Security Principles

- Non-custodial user interaction.
- Least-privilege authorization.
- Infrastructure isolation.
- Controlled permission management.
- Sensitive information protection.
- Independent transaction verification.
- Economic integrity.
- Treasury segregation.
- Explicit data provenance.
- Bounded resource consumption.
- User privacy and ownership isolation.
- Continuous validation.
- Controlled production deployment.
- Responsible vulnerability disclosure.
- Fail-closed behavior for protected operations.

Future capabilities must not bypass established security boundaries or inherit production authorization solely because the underlying application has completed acceptance.

---

## ◈ 01 // Security Architecture

<div align="center">

![Layer](https://img.shields.io/badge/SECURITY-MULTI_LAYER-B49A70?style=for-the-badge&labelColor=101014)

</div>

The ASCENSION security model separates operational infrastructure, external intelligence providers, private user information, and future blockchain payment and treasury systems.

### Core Infrastructure Architecture

```mermaid
flowchart TD
    A["DISCORD NETWORK"]
    B["AUTHORIZATION LAYER"]
    C["ALB3RT // AGENT 001"]

    D["CORE APPLICATION SERVICES"]
    E["AGENC GATEWAY"]

    F["PERSISTENT STORAGE"]
    G["RUNTIME SUPERVISION"]
    H["EXTERNAL DATA PROVIDERS"]
    I["PROTOCOL SAFETY LOCKS"]

    J["ON-CHAIN UTILITY"]
    K["ASCENSION RPG"]

    A --> B --> C

    C --> D
    C --> E

    D --> F
    E --> F

    D --> H
    E --> H

    G --> C
    I --> C

    C -.-> J
    C -.-> K

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014,stroke-width:2px;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8,stroke-width:2px;
    classDef titanium fill:#92949D,stroke:#E5D6B8,color:#101014;
    classDef future fill:#101014,stroke:#92949D,color:#E5D6B8,stroke-dasharray:5 5;

    class A,C gold;
    class B,D,E,F,G dark;
    class I crimson;
    class H titanium;
    class J,K future;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

### Planned Economic Security Architecture

```mermaid
flowchart TD
    A["USER WALLET"] --> B["USER AUTHORIZATION"]
    B --> C["SOLANA BLOCKCHAIN"]

    C --> D["READ-ONLY TRANSACTION VERIFICATION"]
    D --> E["ASCENSION APPLICATION"]

    E --> F["MEMBERSHIP ENTITLEMENTS"]
    E --> G["RPG ACCESS & FULFILLMENT"]

    C --> H["ASCENSION TREASURY"]

    H --> I["OPERATIONS"]
    H --> J["LIQUIDITY SUPPORT"]
    H --> K["ALB3RT BUYBACK & BURN"]
    H --> L["FUNDED REWARDS"]

    M["AGENC GATEWAY"] --> N["OFFICIAL AGENC INTERFACES"]

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014,stroke-width:2px;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8,stroke-width:2px;
    classDef titanium fill:#92949D,stroke:#E5D6B8,color:#101014;

    class A,B,F,G gold;
    class C,D,E,M,N dark;
    class H crimson;
    class I,J,K,L titanium;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

The economic architecture remains a development objective and is not an activated production payment system.

| Security Layer | Responsibility | Status |
| :--- | :--- | :--- |
| Discord | Community access and permissions | Implemented |
| Application | Authorized operational workflows | Implemented |
| Persistent Storage | Application state and private records | Implemented |
| Runtime Supervision | Controlled application lifecycle | Verified |
| Crypto Intelligence | Controlled public market information | Accepted |
| AgenC Gateway | Non-custodial ecosystem interaction | Accepted |
| On-Chain Utility | Expanded public blockchain intelligence | Planned |
| Membership Entitlements | Advanced service access | Planned |
| User Wallet | User-controlled transaction authorization | Planned payment integration |
| Verification Engine | Payment authenticity and integrity | Planned |
| Treasury | Project-owned asset management | Foundation established |
| Cloud Infrastructure | Independent production hosting | Planned |
| ASCENSION RPG | Gameplay and economic integrity | Planned |

---

## ◈ 02 // Wallet Security

<div align="center">

![Custody](https://img.shields.io/badge/USER_CUSTODY-SELF_CONTROLLED-2E7D32?style=for-the-badge&labelColor=101014)

</div>

ASCENSION does not require users to surrender control of their wallets.

Users must never provide:

- Wallet private keys.
- Seed or recovery phrases.
- Discord account passwords.
- Unauthorized personal account access.
- Remote access to personal devices.
- Signatures unrelated to an explicitly requested transaction.

Wallet authorization remains under the control of the user.

Once future payment functionality is activated, a valid payment authorized by the user may transfer the corresponding payment assets to the designated recipient.

ASCENSION does not provide custodial user balances or a withdrawal platform.

### Application Restrictions

The application must not:

- Retain user wallet signing credentials.
- Authorize blockchain transactions on behalf of users.
- Initiate unauthorized wallet withdrawals.
- Require unlimited token spending approvals.
- Hold treasury signing credentials within the Discord runtime.
- Request wallet recovery information.
- Treat public wallet addresses as proof of wallet ownership.
- Expose private user information through public blockchain analytics.

### Public Wallet Intelligence

Public wallet analytics must remain informational.

Reading a public address does not authorize ASCENSION to control, access, or transact with that wallet.

Public blockchain information must not be presented as verified personal identity information without appropriate supporting evidence.

> [!WARNING]
> Never disclose wallet recovery information or private keys to anyone claiming to represent ASCENSION. Neither Crypto Intelligence nor the AgenC Gateway requires access to your wallet signing credentials.

---

## ◈ 03 // AgenC Integration Security

<div align="center">

![Gateway](https://img.shields.io/badge/AGENT_GATEWAY-NON_CUSTODIAL-B49A70?style=for-the-badge&labelColor=101014)
![Status](https://img.shields.io/badge/INTEGRATION-ACCEPTED-2E7D32?style=for-the-badge&labelColor=101014)
![Stage](https://img.shields.io/badge/STAGE_01B-CLOSED-B49A70?style=for-the-badge&labelColor=101014)

</div>

The ASCENSION AgenC Gateway completed its integration, security, resilience, and production acceptance milestones on December 19, 2026.

The Gateway provides an independent Discord-based interface for discovering and understanding the AgenC ecosystem.

### Accepted Capabilities

- Interactive agent and service discovery.
- Public AgenC Marketplace navigation.
- Ecosystem knowledge and documentation.
- Public marketplace statistics.
- Interface and version information.
- Public task discovery.
- Public settlement receipt discovery.
- Private task specification preparation.
- Private draft editing and management.
- Markdown and JSON exports.
- Automated ecosystem change detection.

### Authorization Boundaries

The Gateway enforces:

- Designated Discord server authorization.
- Designated execution channel authorization.
- Existing Crypto role authorization.
- Moderator and Administrator authorization.
- Native administrator authorization where applicable.
- Private denial responses.
- Direct message restrictions.
- Foreign server restrictions.
- Automated account restrictions.
- Owner-bound interaction components.
- Access revalidation during interactive workflows.
- Role revocation protection.

| Channel | Authorized Responsibility |
| :--- | :--- |
| `#agenc-terminal` | User-facing Gateway commands |
| `#agenc-intelligence` | Automated ecosystem intelligence publications |

Gateway access is authorized through the existing Crypto role or approved administrative privileges.

Additional Discord roles are not required for Gateway access.

### Accepted Gateway Commands

| Command | Security Boundary |
| :--- | :--- |
| `/agenc help` | Authorized terminal access |
| `/agenc guide` | Owner-bound interactive knowledge navigation |
| `/agenc updates` | Controlled public ecosystem information |
| `/agenc marketplace` | Public service discovery and approved external navigation |
| `/agenc agents` | Public agent information and owner-bound selection |
| `/agenc stats` | Controlled statistics and interface observations |
| `/agenc tasks` | Public task and settlement information |
| `/agenc drafts` | Private owner-isolated storage and management |

All eight commands can be opened without mandatory technical identifiers.

### Non-Custodial Restrictions

The Gateway does not:

- Hold user wallet credentials.
- Sign blockchain transactions.
- Execute agent hiring automatically.
- Publish private task drafts to AgenC.
- Claim public marketplace tasks automatically.
- Execute task settlement.
- Transfer user assets.
- Request LLM inference on behalf of Gateway users.
- Operate as an autonomous AgenC worker.

Authorization, marketplace execution, payment, and settlement remain outside the ASCENSION Gateway and must occur through independently verified supported interfaces.

The separate AgenC daemon remained stopped during final production acceptance.

### Private Draft Security

Private task drafts use dedicated persistent local storage.

Implemented protections include:

- Owner-bound draft creation.
- Owner isolation.
- Cross-user access rejection.
- Private interactive responses.
- Revision-safe editing.
- Concurrent modification protection.
- Explicit deletion confirmation.
- Revision-safe deletion.
- Modal replay protection.
- Controlled input validation.
- Exact SOL and USDC reward precision.
- Personal and global storage quotas.
- Export without internal owner identifiers.

| Storage Protection | Accepted Limit |
| :--- | ---: |
| Maximum drafts per user | 10 |
| Maximum global drafts | 5,000 |

Drafts are unpublished planning documents rather than funded marketplace tasks.

Users must not include:

- Passwords.
- Wallet private keys.
- Recovery phrases.
- Confidential business credentials.
- Highly sensitive personal information.

Private Discord responses do not imply end-to-end encrypted storage.

### Gateway Resource Protection

<div align="center">

![Resources](https://img.shields.io/badge/RESOURCE_PROTECTION-VERIFIED-2E7D32?style=for-the-badge&labelColor=101014)

</div>

| Resource Control | Accepted Limit |
| :--- | ---: |
| Concurrent upstream HTTP operations | 2 |
| Upstream requests per minute | 30 |
| Concurrent inflight cache keys | 16 |
| Maximum cache entries | 128 |
| Accounted cache capacity | 16 MiB |
| Personal draft quota | 10 |
| Global draft capacity | 5,000 |

Controlled resource acceptance verified:

- Coalescing of 500 identical concurrent requests into one HTTP operation.
- Bounded admission of distinct concurrent queries.
- Controlled rejection of excess requests.
- Two-operation HTTP concurrency enforcement.
- Global request budget enforcement.
- Cache entry and byte capacity enforcement.
- Independent caller cancellation.
- Shared refresh recovery.
- Controlled resource shutdown.

### Data Integrity & External Links

Gateway responses must distinguish between:

- Live observations.
- Cached observations.
- Historical information.
- Partial source availability.
- Unavailable information.

Unavailable task details, prices, settlement receipts, and protocol information must not be fabricated.

External navigation must remain within approved legitimate source boundaries.

External documentation and marketplace content must be treated as data rather than application execution instructions.

### Ecosystem Notification Security

The Gateway intelligence publisher implements:

- Persistent observation baselines.
- Version and documentation change detection.
- Duplicate notification protection.
- Authorized channel verification.
- Publication permission validation.
- Confirmed delivery recording.
- Pending delivery preservation.
- Uncertain delivery isolation.
- Restart recovery.
- Disabled message mentions in automated publications.

Uncertain deliveries are not automatically resent.

Initial observations establish a baseline rather than generating artificial change notifications.

Controlled delivery and recovery behavior has been accepted. Future live notifications depend on detected upstream changes.

### Gateway Acceptance Status

| Security Component | Status |
| :--- | :--- |
| Supported public interface integration | Verified |
| Discord authorization | Verified |
| Owner isolation | Verified |
| Private draft integrity | Verified |
| Role revocation handling | Verified |
| Resource exhaustion protection | Verified |
| Cancellation isolation | Verified |
| External data validation | Verified |
| Persistent notification recovery | Verified |
| Administrative diagnostics | Verified |
| Strict production startup | Verified |
| Remote Discord command contract | Verified |
| Manual functional acceptance | 8/8 |
| Final production acceptance | Completed |

<div align="center">

[![Gateway](https://img.shields.io/badge/AGENT_GATEWAY-DOCUMENTATION-B49A70?style=for-the-badge&labelColor=101014)](docs/agent-gateway.md)
[![Marketplace](https://img.shields.io/badge/AGENC-MARKETPLACE-92949D?style=for-the-badge&labelColor=101014)](https://agenc.ag/browse)

</div>

---

## ◈ 04 // Payment Security

<div align="center">

![Status](https://img.shields.io/badge/PRODUCTION_PAYMENTS-DISABLED-651C2C?style=for-the-badge&labelColor=101014)
![Protocol](https://img.shields.io/badge/ECONOMIC_PROTOCOL-LOCKED-651C2C?style=for-the-badge&labelColor=101014)

</div>

Production payment functionality remains disabled.

Acceptance of Crypto Intelligence and the AgenC Gateway does not authorize public economic operations.

### Planned Payment Architecture

| Payment Category | Proposed Asset | Status |
| :--- | :--- | :--- |
| Advanced On-Chain Utility membership | Native SOL | Planned |
| RPG Agent Initialization | Designated ALB3RT/AGENC LP tokens | Historical proposal pending final RPG economic validation |
| Optional RPG commercial purchases | Native SOL | Planned |

### On-Chain Utility Membership

The proposed advanced On-Chain Utility membership introduces an optional annual service access model.

| Membership Parameter | Proposed Configuration |
| :--- | :--- |
| Annual price | $50 USD equivalent |
| Payment asset | Native SOL |
| Membership duration | 365 days |
| Authorization | Internal service entitlement |
| Additional Discord roles | Not required |
| Production payment status | Disabled |

Existing Crypto Intelligence and AgenC Gateway functionality will remain free.

Basic On-Chain Utility functionality is intended to remain freely accessible under the applicable community authorization requirements.

### Membership Authorization Controls

Before membership activation, the application must verify:

- Existing community access authorization.
- Correct membership ownership.
- Active membership status.
- Verified payment association.
- Membership activation timestamp.
- Membership expiration timestamp.
- Duplicate fulfillment prevention.
- Controlled renewal procedures.
- Persistent entitlement recovery.
- Unauthorized entitlement modification protection.
- Membership revocation or suspension procedures.

Possession of the Crypto role alone will not establish a valid advanced On-Chain Utility membership.

Membership access must not automatically grant moderation privileges, administrative privileges, or RPG initialization.

### RPG Initialization

The historical economic foundation proposed a one-time initialization contribution equivalent to $50 USD in the designated ALB3RT/AGENC LP asset.

The final RPG payment and economic model remains subject to separate design, security validation, and production acceptance.

Optional Ascension Passes, ASCENSION Armory content, skins, cosmetics, and other commercial products are intended to use SOL.

### Transaction Verification Requirements

Before economic activation, payment verification must establish:

- Correct blockchain network.
- Authentic transaction signature.
- Required transaction finality.
- Successful transaction execution.
- Authorized payment asset.
- Exact designated LP mint when applicable.
- Correct receiving wallet or token account.
- Actual received quantity.
- Verified payer association.
- Valid quotation or order reference.
- Transaction-to-order association.
- Duplicate transaction protection.
- Quotation expiration enforcement.
- Atomic local fulfillment.
- Idempotent fulfillment behavior.

Screenshots, wallet labels, token symbols, and unverified links cannot independently establish payment authenticity.

### Planned Payment Fulfillment

```mermaid
flowchart TD
    A["PAYMENT REQUEST"] --> B["VALIDATED ORDER"]
    B --> C["USER AUTHORIZATION"]
    C --> D["SOLANA TRANSACTION"]
    D --> E["TRANSACTION VERIFICATION"]
    E --> F{"SECURITY CHECKS PASSED?"}
    F -->|Yes| G["RECORD VERIFIED PAYMENT"]
    G --> H["FULFILL ORDER ONCE"]
    F -->|No| I["REJECT OR MANUAL REVIEW"]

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

Invalid, expired, incomplete, or ambiguous payments must not automatically grant access or commercial fulfillment.

Exceptional payment recovery, reconciliation, refund, and renewal procedures must be defined before activation.

> [!IMPORTANT]
> The proposed membership model is not yet active. Users must not send funds based solely on development documentation or unofficial payment requests.

---

## ◈ 05 // LP Valuation & Market Integrity

<div align="center">

![Valuation](https://img.shields.io/badge/LP_VALUATION-DYNAMIC-B49A70?style=for-the-badge&labelColor=101014)
![Status](https://img.shields.io/badge/IMPLEMENTATION-PLANNED-92949D?style=for-the-badge&labelColor=101014)

</div>

Any future USD-equivalent LP initialization model requires dependable valuation of the designated ALB3RT/AGENC LP asset.

### Valuation Requirements

- Reliable ALB3RT and AGENC market prices.
- Verified pool reserves.
- Effective LP token supply.
- Correct token decimal handling.
- Market liquidity assessment.
- Independent price source evaluation.
- Price freshness checks.
- Abnormal deviation detection.
- Market manipulation safeguards.
- External provider failure handling.

### SOL Membership Quotation Requirements

Future SOL-denominated membership quotations require:

- Reliable SOL/USD pricing.
- Exact SOL denomination handling.
- Bounded quotation validity.
- Transparent payable quantities.
- Defined rounding rules.
- Stale price rejection.
- Controlled handling of unavailable market data.
- Persistent quotation-to-payment association.

### Payment Quotation Controls

- Limited quotation validity periods.
- Fixed payment quantity during each valid quotation.
- Independent valuation checks where feasible.
- Configurable price deviation thresholds.
- Minimum liquidity requirements where applicable.
- Rejection of stale or inconsistent market data.
- Suspension of unreliable quotations.

A single displayed wallet valuation is insufficient to establish reliable LP pricing.

> [!IMPORTANT]
> Payment quotations must remain unavailable whenever reliable valuation cannot be established.

---

## ◈ 06 // Treasury Security

<div align="center">

![Treasury](https://img.shields.io/badge/NETWORK-TREASURY-B49A70?style=for-the-badge&labelColor=101014)
![Architecture](https://img.shields.io/badge/WALLET_STRUCTURE-SEGREGATED-92949D?style=for-the-badge&labelColor=101014)

</div>

The economic foundation defines three distinct project wallet responsibilities.

| Wallet | Primary Responsibility |
| :--- | :--- |
| ASCENSION // Treasury | Liquidity, Fee Key NFTs, and revenue management |
| ASCENSION // Operations | Authorized infrastructure and development expenses |
| ASCENSION // Rewards | Funded community and gameplay distributions |

Wallet designation establishes organizational separation but does not constitute independent security certification.

### Required Treasury Controls

- Separation of wallet responsibilities.
- Secure offline recovery procedures.
- Restricted signing credential access.
- Destination address verification.
- Explicit transaction authorization.
- Persistent treasury transaction records.
- Periodic balance reconciliation.
- Documented expense approvals.
- Operational reserve management.
- Treasury incident response procedures.
- Revenue source separation.
- Independent accounting of locked and available assets.

### Planned Membership Revenue Allocation

The proposed On-Chain Utility membership model introduces the following target allocation.

| Allocation | Proposed Share |
| :--- | ---: |
| Operations & Development | 70% |
| ALB3RT/AGENC Liquidity Support | 20% |
| ALB3RT Buyback & Burn | 10% |

```mermaid
flowchart TD
    A["VERIFIED SOL MEMBERSHIP REVENUE"]
    B["TREASURY ACCOUNTING"]
    C["OPERATING COST & RESERVE REVIEW"]

    D["70%<br/>OPERATIONS & DEVELOPMENT"]
    E["20%<br/>LIQUIDITY SUPPORT"]
    F["10%<br/>ALB3RT BUYBACK & BURN"]

    G["TRANSACTION RECONCILIATION"]
    H["PUBLIC TRANSPARENCY REPORT"]

    A --> B --> C

    C --> D
    C --> E
    C --> F

    D --> G
    E --> G
    F --> G

    G --> H

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014,stroke-width:2px;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8,stroke-width:2px;
    classDef titanium fill:#92949D,stroke:#E5D6B8,color:#101014;

    class A,H gold;
    class B,C,G dark;
    class D crimson;
    class E,F titanium;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

The proposed allocation is specific to future On-Chain Utility membership revenue.

The percentages remain subject to financial sustainability, verified operating expenses, appropriate reserves, and final treasury acceptance.

Insufficient revenue or exceptional operational expenses may require deferral of discretionary allocations.

### Operations & Development

Authorized future operating expenses may include:

- Cloud infrastructure.
- Blockchain RPC services.
- Helius API services.
- Market data providers.
- Monitoring infrastructure.
- Backup infrastructure.
- Development environments.
- Development tools and AI service subscriptions.
- Security and maintenance expenses.

Project development subscriptions do not authorize the use of personal account credentials within the production application.

### Buyback & Burn Security

The proposed ALB3RT buyback and burn mechanism remains inactive.

Before implementation, every authorized operation must establish:

- Available and verified funding.
- Approved treasury allocation.
- Correct network and token mint.
- Authorized execution interface.
- Transaction cost evaluation.
- Appropriate slippage and execution controls.
- Explicit transaction confirmation.
- Verified purchase records.
- Independently verifiable token burn records.
- Persistent treasury reconciliation.
- Transparent public reporting.

A token transfer to an inaccessible address must not automatically be represented as a verified reduction of token supply.

Actual token burn operations must be independently verifiable.

Initial operations are intended to remain manually authorized and separate from the Discord runtime.

Automated buybacks, token burns, and treasury execution require separate development and security acceptance.

### Planned Treasury Enhancements

- Multisignature feasibility evaluation.
- Hardware wallet integration.
- Transaction approval policies.
- Spending limits.
- Independent transaction review.
- Read-only treasury monitoring.
- Public monthly treasury reporting.
- Membership revenue reconciliation.
- Liquidity support records.
- Buyback and burn records.
- Treasury Explorer integration.

Treasury Explorer remains a proposed On-Chain Utility expansion.

Treasury signing credentials must remain isolated from application infrastructure.

Public wallet addresses and authorized transaction references may be disclosed for transparency.

Signing credentials and recovery information must remain private.

---

## ◈ 07 // Permanent Liquidity Security

<div align="center">

![Liquidity](https://img.shields.io/badge/LIQUIDITY-ALB3RT%2FAGENC-B49A70?style=for-the-badge&labelColor=101014)
![Protocol](https://img.shields.io/badge/PROTOCOL-RAYDIUM-92949D?style=for-the-badge&labelColor=101014)
![Lock](https://img.shields.io/badge/INITIAL_LOCK-COMPLETED-2E7D32?style=for-the-badge&labelColor=101014)

</div>

Raydium liquidity infrastructure provides the foundation of the intended permanent liquidity strategy.

An initial partial ALB3RT/AGENC LP position was permanently locked using Raydium Burn & Earn during the previously recorded economic foundation milestone.

### Permanent Liquidity Principles

- Locked liquidity principal cannot be withdrawn through the intended locking mechanism.
- Locked principal is not available operating revenue.
- Eligible trading fees may be collected through the associated Fee Key NFT.
- Future initialization LP contributions are intended to be locked in documented batches, subject to final RPG economic design.
- Locked and unlocked positions require separate accounting.
- Membership-funded liquidity support must remain distinguishable from RPG initialization liquidity.

### Lock Authorization Requirements

Every permanent locking operation requires:

- Designated pool verification.
- LP mint verification.
- Authentic locking interface verification.
- Exact LP quantity confirmation.
- Acknowledgment of irreversibility.
- Resulting transaction verification.
- Fee Key NFT issuance records where applicable.
- Fee Key NFT ownership verification.

### Fee Key NFT Protection

<div align="center">

![Asset](https://img.shields.io/badge/ASSET-FEE_KEY_NFT-651C2C?style=for-the-badge&labelColor=101014)

</div>

Fee Key NFTs represent treasury-controlled rights associated with eligible trading fee collection.

Their protection requires:

- Restricted transfer authorization.
- Prevention of unauthorized listing or sale.
- Protection against accidental burning.
- Verified ownership records.
- Secure recovery procedures.
- Periodic ownership checks.
- Documented fee collection procedures.

> [!CAUTION]
> Permanent liquidity locking is irreversible. Loss or unauthorized transfer of a Fee Key NFT may compromise the associated fee collection rights.

Actual trading fee harvesting remains pending operational validation.

Permanent liquidity does not remove market, token, smart contract, or third-party protocol risks.

---

## ◈ 08 // Economic Integrity & Reward Security

<div align="center">

![Economy](https://img.shields.io/badge/ECONOMY-REVENUE_FUNDED-B49A70?style=for-the-badge&labelColor=101014)

</div>

The ASCENSION economic framework separates permanently locked liquidity from resources available for project operations.

Sustainable Economy is a supporting framework across the four ASCENSION pillars rather than an independent gameplay or service pillar.

### Potential Revenue Sources

- Verified On-Chain Utility membership revenue.
- Realized SOL commercial revenue.
- Allocated ALB3RT creator fees.
- Successfully collected eligible liquidity trading fees.

Only available and reconciled revenue may be treated as usable project resources.

### Economic Separation

| Economic Component | Responsibility |
| :--- | :--- |
| Membership revenue | Infrastructure sustainability and approved revenue allocations |
| Liquidity principal | Designated liquidity support |
| RPG commercial revenue | Future gameplay-related commercial activities |
| Reward reserves | Specifically funded community and gameplay distributions |
| Buyback & burn allocation | Separately authorized ALB3RT operations |

Revenue allocated to one responsibility must not be silently reused for another.

### Reward Distribution Controls

- Distributions must be supported by available resources.
- Reward budgets require prior allocation.
- Permanently locked principal cannot fund rewards.
- Unrealized income cannot be treated as available revenue.
- Operating costs and reserves require prior consideration.
- Duplicate claims must be prevented.
- Distribution records must be maintained.
- Eligibility must be verifiable.
- Distributions must stop when funding is insufficient.
- Reward eligibility must not imply a guaranteed payment.
- Automated distributions require separate production acceptance.

### Internal Gameplay Resources

Network Credits and XP are intended to support internal gameplay and progression.

Network Credits are non-redeemable gameplay resources and do not establish claims against project treasury assets.

ASCENSION Armory will provide optional RPG equipment, cosmetics, and collectibles.

Its economic functionality remains planned.

Any future agent initialization purchase will grant defined access or gameplay functionality rather than establish an investment deposit.

ASCENSION does not promise investment returns, token appreciation, passive income, or guaranteed rewards.

---

## ◈ 09 // Discord Security

<div align="center">

![Access](https://img.shields.io/badge/ACCESS-ROLE_BASED-B49A70?style=for-the-badge&labelColor=101014)
![Status](https://img.shields.io/badge/CORE_SECURITY-VERIFIED-2E7D32?style=for-the-badge&labelColor=101014)
![Gateway](https://img.shields.io/badge/GATEWAY_SECURITY-VERIFIED-2E7D32?style=for-the-badge&labelColor=101014)

</div>

The accepted infrastructure includes role-based authorization, moderation services, protected operational channels, administrative safeguards, and AgenC Gateway access protection.

### Implemented Permission Controls

- Role-based access restrictions.
- Server-side command authorization.
- Role hierarchy validation.
- Protected administrative workflows.
- Restricted operational channels.
- Controlled role management.
- Persistent moderation records.
- Security event notifications.
- Auditable administrative operations.
- Administrative confirmation mechanisms.
- Owner-bound Gateway interactions.
- Interactive permission revalidation.
- Controlled command cooldowns.
- Private authorization denial responses.

### Accepted Permission Architecture

| Component | Core Baseline | Integrated Baseline |
| :--- | ---: | ---: |
| Core slash commands | 23 | 23 |
| Global command registrations | 23 | 24 |
| AgenC Gateway subcommands | — | 8 |
| Executable slash functionalities | 23 | 31 |
| Original Core permission matrices | 23 | Preserved |
| Original protected operational channels | 6 | Preserved |
| Dedicated AgenC channels | — | 2 |
| Remaining protocol safety locks | 11 | 10 |

The registered `/agenc` group contains eight subcommands and is counted once in the global command inventory.

### Community Access Model

| Access Category | Current Policy |
| :--- | :--- |
| `@everyone` | No unrestricted access to protected operational channels |
| Crypto | Authorized Crypto Intelligence and AgenC Gateway access |
| Moderator | Authorized operational access subject to controls |
| Administrator | Authorized administrative and operational access subject to controls |
| Advanced On-Chain Utility | Planned internal membership entitlement |
| RPG progression access | Planned separate initialization requirements |

Membership entitlement and future RPG progression must remain independent from moderation and administrative authority.

### Moderation Infrastructure

The core moderation system includes:

- Warning management.
- Timeout management.
- Authorized member removal.
- Ban and unban workflows.
- Persistent moderation cases.
- Moderation delivery tracking.
- Security notifications.
- Permission enforcement.

Administrative and moderation privileges remain restricted to authorized roles.

### Remote Command Protection

The accepted runtime includes protection against unauthorized automatic Discord command synchronization.

Remote command registration and reconciliation require controlled deployment procedures.

The Gateway command consolidation preserved:

- All 23 original Core command definitions.
- The existing AgenC command group identity.
- Server-only interaction policy.
- Server-only installation policy.

The latest Gateway command update used a controlled modification of the existing registration rather than a bulk command overwrite.

### Community Protection

Community members should remain alert to:

- Administrator impersonation.
- Unauthorized payment requests.
- Fraudulent support messages.
- Malicious marketplace links.
- Unexpected wallet connection requests.
- Fake reward announcements.
- Unauthorized role assignment offers.
- Fake membership activation messages.
- Fraudulent token launch notifications.
- Unverified treasury or buyback announcements.

> [!WARNING]
> An unsolicited Discord message requesting payment, credentials, or wallet access must not be treated as an authorized ASCENSION operation.

---

## ◈ 10 // Application & Infrastructure Security

<div align="center">

![Infrastructure](https://img.shields.io/badge/INFRASTRUCTURE-ISOLATED-92949D?style=for-the-badge&labelColor=101014)
![Core](https://img.shields.io/badge/CORE_BASELINE-VERIFIED-2E7D32?style=for-the-badge&labelColor=101014)
![Gateway](https://img.shields.io/badge/INTEGRATED_BASELINE-VERIFIED-2E7D32?style=for-the-badge&labelColor=101014)

</div>

Core infrastructure completed production acceptance on December 18, 2026.

The integrated AgenC Gateway completed production acceptance on December 19, 2026.

### Infrastructure Controls

- Environment-based credential management.
- Restricted filesystem permissions.
- Private application source management.
- Separation of public documentation and private infrastructure.
- Dependency validation.
- Persistent database integrity checks.
- Controlled backup procedures.
- Application logging.
- Controlled deployment procedures.
- Verified private recovery baselines.
- Controlled source integrity verification.
- Isolated acceptance environments.

### Runtime Security

The accepted runtime includes:

- Strict startup requirements.
- Exact module contract validation.
- Exact command contract validation.
- Partial startup failure handling.
- Controlled resource cleanup.
- Singleton process enforcement.
- Process supervision.
- Idempotent shutdown behavior.
- Controlled shutdown deadline.
- Persistent application recovery.
- Controlled restart validation.
- Gateway resource lifecycle management.
- Automatic command synchronization restrictions.

### Integrated Production Modules

| Module | Status |
| :--- | :--- |
| Community | Accepted |
| Crypto Intelligence | Accepted |
| News Intelligence | Accepted |
| Market Alerts | Accepted |
| Network Security | Accepted |
| ASCENSION Terminal | Accepted |
| Administration | Accepted |
| AgenC Gateway | Accepted |

### External Service Controls

- Input validation.
- Request timeout handling.
- Controlled retry behavior.
- Rate-limit handling.
- Provider failure isolation.
- Validation of external data.
- Restricted execution privileges.
- Shared request coalescing.
- Bounded response processing.
- Bounded cache storage.
- External link validation.
- Stale data disclosure.
- Partial failure handling.

### Intelligence Delivery Security

Persistent intelligence delivery records support publication traceability and restart recovery.

Implemented safeguards include:

- Persistent delivery reservations.
- Duplicate publication protection.
- Transactional local delivery records.
- Delivery status tracking.
- Bounded message reconciliation.
- Publication budget enforcement.
- Historical record preservation.
- Persistent source observation baselines.
- Confirmed delivery tracking.
- Uncertain delivery isolation.

Ambiguous or uncertain deliveries are not automatically resent.

### Delivery Integrity Model

```mermaid
flowchart TD
    A["INTELLIGENCE CANDIDATE"]
    B["DUPLICATE & BUDGET CHECKS"]
    C["PERSISTENT RESERVATION"]
    D["DISCORD PUBLICATION"]
    E{"DELIVERY CONFIRMED?"}
    F["TRANSACTIONAL LOCAL RECORD"]
    G["UNCERTAIN DELIVERY"]
    H["CONTROLLED RECONCILIATION"]
    I["CONFIRMED RECORD"]
    J["RETAIN UNCERTAIN STATE"]

    A --> B --> C --> D --> E
    E -->|Yes| F --> I
    E -->|Uncertain| G --> H
    H -->|Verified| F
    H -->|Not Verified| J

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8;
    classDef success fill:#2E7D32,stroke:#B49A70,color:#FFFFFF;

    class A,E gold;
    class B,C,D,F,H dark;
    class G,J crimson;
    class I success;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

Discord and SQLite do not share a single atomic transaction.

Recovery mechanisms mitigate delivery uncertainty without guaranteeing exactly-once delivery across external systems.

Gateway deliveries marked uncertain remain excluded from automatic replay.

### Protocol Safety Locks

<div align="center">

![Locks](https://img.shields.io/badge/PROTOCOL_LOCKS-10%2F10-651C2C?style=for-the-badge&labelColor=101014)
![Gateway](https://img.shields.io/badge/AGENC_GATEWAY-AUTHORIZED-2E7D32?style=for-the-badge&labelColor=101014)

</div>

The AgenC Gateway was independently authorized following its acceptance.

All ten remaining protected protocol capabilities retain their original locked status.

| Protected Capability | Status |
| :--- | :--- |
| Administrative automatic cleanup | Locked |
| Administrative maintenance | Locked |
| LP payments | Locked |
| Future market intelligence protocol | Locked |
| Automatic moderation punishment | Locked |
| General payments | Locked |
| Reward distributions | Locked |
| RPG gameplay protocol | Locked |
| SOL payments | Locked |
| Treasury automation | Locked |

The future market intelligence protocol lock is separate from the already accepted Core Crypto Intelligence functionality.

Additional operational restrictions remain in effect:

| Operational Control | Status |
| :--- | :--- |
| Automatic local service startup | Disabled at final acceptance |
| Automatic remote command synchronization | Blocked |
| Autonomous AgenC daemon | Stopped at final acceptance |
| Production economic execution | Disabled |

Activation of protected capabilities requires separate authorization and acceptance.

### Database Security

The integrated production environment uses persistent storage for Core services, Gateway intelligence state, and private task drafts.

Final database reconciliation verified:

- Integrity of all three production databases.
- Foreign key integrity.
- Preservation of logical database records.
- Verified raw recovery backups.
- Verified reconciled recovery backups.
- Controlled database connection shutdown.
- Clean database state following reconciliation.

The final private release recovery archive contains 64 verified files and excludes environment secrets.

Private production data and recovery materials are not included in the public development documentation.

### Private Infrastructure Protection

The public development repository must not contain:

- Application credentials.
- Discord bot tokens.
- Private API credentials.
- Wallet signing information.
- Production databases.
- Private task drafts.
- Private runtime configurations.
- Internal recovery archives.
- Sensitive operational logs.
- Cloud access credentials.
- SSH private keys.
- Unredacted user records.

---

## ◈ 11 // Data Privacy

ASCENSION aims to minimize operational data collection and restrict access according to application requirements.

### Current Operational Data

Depending on enabled functionality, stored information may include:

- Discord user identifiers.
- Agent profiles.
- User alert configurations.
- Moderation records.
- Administrative audit records.
- Intelligence publication records.
- Gateway source observations.
- Gateway notification delivery states.
- Private task specifications.
- Draft ownership references.
- Draft revision information.

### Private Draft Data

Private Gateway drafts remain isolated from public marketplace information.

They are not automatically:

- Published to AgenC.
- Sent to external LLM providers.
- Disclosed to other community members.
- Included in public Gateway intelligence publications.
- Exported with internal owner identifiers.
- Converted into funded blockchain transactions.

Application maintainer access and infrastructure recovery access must remain restricted to authorized operational purposes.

Users must not include sensitive credentials or highly confidential personal information in task drafts.

### Future Operational Data

Planned features may require:

- On-Chain Utility membership records.
- Membership expiration timestamps.
- User-authorized public wallet addresses.
- Blockchain transaction references.
- Payment verification records.
- Commercial fulfillment records.
- Gameplay progression.
- Inventory and equipment records.
- Reward eligibility information.

### Data Protection Requirements

- Collect only information required for authorized functionality.
- Keep user-specific records separate from public intelligence.
- Restrict administrative access.
- Avoid exposing private identifiers in public reports.
- Protect private backups.
- Redact credentials and sensitive user information from diagnostics.
- Define appropriate retention and deletion procedures.
- Prevent unauthorized cross-user data access.

Public blockchain transactions remain visible through blockchain infrastructure.

Private application records and sensitive configurations must remain excluded from public development materials.

Data retention and deletion procedures will continue to evolve alongside application development and applicable requirements.

---

## ◈ 12 // Incident Response

<div align="center">

![Response](https://img.shields.io/badge/INCIDENT_RESPONSE-CONTAINMENT_FIRST-651C2C?style=for-the-badge&labelColor=101014)

</div>

Incident response prioritizes containment, evidence preservation, investigation, remediation, and controlled recovery.

```mermaid
flowchart TD
    A["SECURITY INCIDENT DETECTED"]
    B["ASSESS & CONTAIN"]
    C["SUSPEND AFFECTED FUNCTIONALITY"]
    D["PRESERVE RELEVANT EVIDENCE"]
    E["INVESTIGATE ROOT CAUSE"]
    F["IMPLEMENT REMEDIATION"]
    G["VALIDATE SECURITY CONTROLS"]
    H["CONTROLLED SERVICE RECOVERY"]
    I["APPROPRIATE INCIDENT SUMMARY"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8;

    class A,B,C crimson;
    class D,E,F,G dark;
    class H,I gold;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

### Core Infrastructure Remediation

| Development Area | Resolution |
| :--- | :--- |
| Partial Startup | Resolved |
| Partial Resource Cleanup | Resolved |
| Shutdown Idempotency | Resolved |
| Shutdown Deadline | Implemented and fixture-validated |
| News Delivery Traceability | Verified |
| News Delivery Atomicity | Mitigated through persistent recovery |
| SQLite Migration & Persistence | Verified |
| Solana RSS Availability | Non-blocking maintenance |

### Gateway Remediation & Acceptance

| Development Area | Resolution |
| :--- | :--- |
| Partial interface response failures | Isolated |
| Invalid protocol data | Rejected |
| Unauthorized Gateway access | Controlled |
| Foreign draft access | Rejected |
| Modal replay | Protected |
| Concurrent draft edits | Revision-protected |
| Stale draft deletion | Rejected |
| Resource exhaustion | Bounded |
| Shared request cancellation | Isolated |
| Uncertain notification delivery | Persistent recovery |
| Remote command reconciliation | Verified |
| Database reconciliation | Verified |

### Service Suspension Conditions

Affected intelligence functionality may require suspension when:

- External providers return inconsistent or unreliable information.
- Required data provenance cannot be established.
- Resource protection mechanisms fail.
- Unauthorized access is detected.
- Private data isolation is compromised.
- Application credentials are suspected of compromise.
- Critical application vulnerabilities are discovered.

### Payment Suspension Conditions

Future payment functionality must be suspended when:

- Reliable SOL or LP valuation cannot be established.
- Transaction verification fails unexpectedly.
- Treasury compromise is suspected.
- Duplicate fulfillment vulnerabilities are identified.
- Required blockchain infrastructure becomes unavailable.
- Relevant external protocols experience security incidents.
- Membership entitlement integrity cannot be guaranteed.
- Payment reconciliation becomes unreliable.

### Treasury Suspension Conditions

Future treasury operations must be suspended when:

- Available balances cannot be reconciled.
- Signing credentials may be compromised.
- Destination authenticity cannot be verified.
- Unauthorized transactions are detected.
- Operational reserves become insufficient.
- Reliable execution parameters cannot be established.

Service recovery requires appropriate validation before affected capabilities are reactivated.

---

## ◈ 13 // Production Activation Requirements

<div align="center">

![Core](https://img.shields.io/badge/CORE_ACCEPTANCE-COMPLETED-2E7D32?style=for-the-badge&labelColor=101014)
![Gateway](https://img.shields.io/badge/GATEWAY_ACCEPTANCE-COMPLETED-2E7D32?style=for-the-badge&labelColor=101014)
![Payments](https://img.shields.io/badge/ECONOMIC_ACTIVATION-PENDING-651C2C?style=for-the-badge&labelColor=101014)

</div>

Core infrastructure, AgenC Gateway, On-Chain Utility, cloud deployment, RPG development, and public economic activation are separate acceptance milestones.

### Core Application Security

- [x] Production integration testing.
- [x] Discord permission validation.
- [x] Administrative authorization testing.
- [x] Database integrity validation.
- [x] Core credential isolation review.
- [x] Backup and recovery validation.
- [x] Runtime supervision validation.
- [x] Singleton enforcement validation.
- [x] Controlled startup and shutdown validation.
- [x] Persistence and restart recovery validation.
- [x] Remote command contract verification.
- [x] Final production acceptance.
- [x] Core infrastructure closure.

### AgenC Gateway Security

- [x] Supported public interface verification.
- [x] Non-custodial interaction validation.
- [x] Public marketplace discovery validation.
- [x] Public agent discovery validation.
- [x] Public task and receipt validation.
- [x] Private task draft validation.
- [x] Owner isolation.
- [x] Discord authorization validation.
- [x] Role revocation protection.
- [x] Resource exhaustion protection.
- [x] Cache and concurrency validation.
- [x] Persistent notification recovery.
- [x] Administrative diagnostics integration.
- [x] Strict startup and shutdown validation.
- [x] Remote command reconciliation.
- [x] Manual functional acceptance.
- [x] Final database reconciliation.
- [x] Private release archive verification.
- [x] Final production acceptance.
- [x] Stage 01-B closure.

### On-Chain Utility Security

- [ ] Supported Pump.fun interface evaluation.
- [ ] PumpSwap data interface evaluation.
- [ ] Solana RPC infrastructure evaluation.
- [ ] Provider authorization and usage review.
- [ ] Public data provenance validation.
- [ ] Token identity validation.
- [ ] Market data freshness enforcement.
- [ ] Malformed data protection.
- [ ] Observable risk indicator validation.
- [ ] Resource and request budget enforcement.
- [ ] Provider cost controls.
- [ ] Radar acceptance.
- [ ] Sentinel acceptance.
- [ ] Intelligence Reports acceptance.
- [ ] Integrated production acceptance.

### Membership Security

- [ ] SOL quotation validation.
- [ ] Membership payment association.
- [ ] Wallet ownership verification where required.
- [ ] SOL transaction verification.
- [ ] Internal membership entitlement storage.
- [ ] Access expiration enforcement.
- [ ] Membership renewal protection.
- [ ] Duplicate fulfillment prevention.
- [ ] Unauthorized entitlement modification protection.
- [ ] Payment recovery and reconciliation.
- [ ] Membership production acceptance.

### Payment Security

- [ ] LP valuation reliability.
- [ ] Market manipulation safeguards.
- [ ] Payment quotation validation.
- [ ] Wallet ownership verification.
- [ ] LP transaction verification.
- [ ] SOL transaction verification.
- [ ] Duplicate transaction prevention.
- [ ] Atomic local fulfillment validation.
- [ ] Payment exception handling.
- [ ] Payment recovery and reconciliation procedures.

### Treasury Security

- [ ] Treasury authorization procedures.
- [ ] Signing credential isolation validation.
- [ ] Fee Key NFT protection procedures.
- [ ] Actual fee harvesting validation.
- [ ] Permanent liquidity batch procedures.
- [ ] Treasury accounting validation.
- [ ] Final revenue allocation policy.
- [ ] Operational reserve requirements.
- [ ] Liquidity support execution controls.
- [ ] ALB3RT buyback verification.
- [ ] ALB3RT burn verification.
- [ ] Transparent treasury reporting.
- [ ] Economic incident response readiness.

### Cloud Infrastructure Security

- [ ] Cloud provider evaluation.
- [ ] Production environment isolation.
- [ ] Secure remote administration.
- [ ] SSH access hardening.
- [ ] Firewall configuration.
- [ ] Restricted service privileges.
- [ ] Production credential migration.
- [ ] Secure database migration.
- [ ] Backup encryption and protection.
- [ ] External recovery backup validation.
- [ ] Automated process supervision.
- [ ] Infrastructure monitoring.
- [ ] Resource and cost limit configuration.
- [ ] Controlled deployment and rollback.
- [ ] Disaster recovery testing.
- [ ] Prevention of duplicate production instances.
- [ ] Cloud production acceptance.

### RPG & ASCENSION Armory Security

- [ ] Agent initialization authorization.
- [ ] Character ownership isolation.
- [ ] Persistent inventory integrity.
- [ ] Item ownership verification.
- [ ] Commercial fulfillment validation.
- [ ] Duplicate item prevention.
- [ ] Reward eligibility validation.
- [ ] Gameplay economy integrity.
- [ ] Unauthorized progression prevention.
- [ ] Contract execution validation.
- [ ] Combat integrity validation.
- [ ] Exploit and abuse protection.
- [ ] Seasonal state recovery.
- [ ] RPG integration acceptance.

> [!IMPORTANT]
> Acceptance of the Core infrastructure and AgenC Gateway does not authorize the activation of On-Chain Utility memberships, payments, treasury operations, cloud production, or RPG gameplay. Each protected capability requires its own validation and authorization.

---

## ◈ 14 // Reporting a Vulnerability

<div align="center">

![Disclosure](https://img.shields.io/badge/DISCLOSURE-RESPONSIBLE-B49A70?style=for-the-badge&labelColor=101014)

</div>

Potential vulnerabilities should be reported privately and responsibly.

### Reporting Procedure

1. Avoid exploiting the suspected vulnerability.
2. Do not access or alter other users' information.
3. Avoid public disclosure of sensitive technical details.
4. Contact the project maintainer privately through the ASCENSION Discord community.
5. Describe the affected component and potential impact.
6. Provide safe reproduction instructions and sanitized evidence.

### Recommended Report Contents

| Field | Description |
| :--- | :--- |
| Summary | Description of the suspected vulnerability |
| Component | Affected system or service |
| Impact | Potential security consequences |
| Reproduction | Safe reproduction instructions |
| Evidence | Sanitized supporting material |
| Mitigation | Proposed remediation, if available |

Never include private keys, passwords, recovery phrases, or application credentials in a report.

### Responsible Disclosure

ASCENSION welcomes constructive security research.

Allow reasonable time for investigation and remediation before publishing vulnerability details.

Security research must not disrupt production services, access private data without authorization, or involve unauthorized blockchain transactions.

ASCENSION does not currently operate a formal bug bounty program.

---

## ◈ 15 // Third-Party Infrastructure

ASCENSION uses external services and plans additional integrations as development progresses.

### Current External Integrations

- Discord.
- CoinGecko.
- DexScreener.
- Jupiter.
- Helius.
- RSS intelligence providers.
- Supported public AgenC interfaces.
- Public AgenC documentation sources.

### Established Economic Infrastructure

- Solana.
- Raydium.
- ALB3RT/AGENC liquidity infrastructure.

### Planned On-Chain Utility Integrations

- Pump.fun.
- PumpSwap.
- Expanded Solana RPC infrastructure.
- Supported blockchain information providers.
- Additional market data interfaces.
- Future on-chain monitoring services.
- Cloud hosting and infrastructure providers.

External services operate independently of ASCENSION.

Their availability, functionality, security, pricing, and operational policies remain outside the direct control of the project.

Users should independently verify official interfaces before authorizing blockchain transactions.

Future integrations require technical evaluation and separate security acceptance.

---

## ◈ 16 // Development Security Status

<div align="center">

![Development](https://img.shields.io/badge/DEVELOPMENT-ACTIVE-B49A70?style=for-the-badge&labelColor=101014)
![Core](https://img.shields.io/badge/CORE_INFRASTRUCTURE-100%25-B49A70?style=for-the-badge&labelColor=101014)
![Gateway](https://img.shields.io/badge/AGENC_GATEWAY-100%25-B49A70?style=for-the-badge&labelColor=101014)
![Audit](https://img.shields.io/badge/INDEPENDENT_AUDIT-NOT_COMPLETED-92949D?style=for-the-badge&labelColor=101014)

</div>

### Accepted Core Baseline

<div align="center">

![Checks](https://img.shields.io/badge/CORE_VALIDATION_CHECKS-45180-B49A70?style=for-the-badge&labelColor=101014)
![Milestones](https://img.shields.io/badge/MILESTONES-16%2F16-B49A70?style=for-the-badge&labelColor=101014)

🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨🟨

**CORE INFRASTRUCTURE // 100% COMPLETE**

</div>

### Accepted Integrated Baseline

<div align="center">

![Checks](https://img.shields.io/badge/TOTAL_VALIDATION_CHECKS-49665-B49A70?style=for-the-badge&labelColor=101014)
![Gateway](https://img.shields.io/badge/GATEWAY_VALIDATION_CHECKS-4485-B49A70?style=for-the-badge&labelColor=101014)
![Modules](https://img.shields.io/badge/MODULES-8%2F8-2E7D32?style=for-the-badge&labelColor=101014)
![Locks](https://img.shields.io/badge/PROTOCOL_LOCKS-10%2F10-651C2C?style=for-the-badge&labelColor=101014)

**STAGE 01-B // AGENC GATEWAY — CLOSED**

</div>

| Validation Metric | Core Baseline | Integrated Baseline |
| :--- | ---: | ---: |
| Core infrastructure milestones | 16/16 | 16/16 |
| Accumulated accepted validation checks | 45,180 | 49,665 |
| Gateway accepted checks | — | 4,485 |
| Integrated production modules | 7 | 8 |
| Original Core commands | 23 | 23 |
| Registered global commands | 23 | 24 |
| Gateway subcommands | — | 8 |
| Executable slash functionalities | 23 | 31 |
| Original manual Core functional checks | 10/10 | Preserved |
| Manual Gateway command acceptance | — | 8/8 |
| Original command permission matrices | 23 | Preserved |
| Original protected operational channels | 6 | Preserved |
| Dedicated AgenC channels | — | 2 |
| Remaining protocol safety locks | 11 | 10 |
| Reconciled production databases | — | 3/3 |
| Verified final recovery archive files | — | 64 |

Automated validation totals represent accumulated accepted checks across development, integration, recovery, and acceptance runs rather than unique test cases.

### Current Security Matrix

| Security Component | Status |
| :--- | :--- |
| Development environment | 🟢 Completed |
| Application infrastructure isolation | 🟢 Established |
| Database integrity | 🟢 Verified |
| Core application validation | 🟢 Accepted |
| Discord moderation infrastructure | 🟢 Implemented |
| Command permission enforcement | 🟢 Verified |
| Administrative safeguards | 🟢 Implemented |
| Runtime supervision | 🟢 Verified |
| Singleton enforcement | 🟢 Verified |
| Controlled restart recovery | 🟢 Verified |
| Remote command contract | 🟢 Verified |
| Intelligence delivery traceability | 🟢 Verified |
| Private recovery baseline | 🟢 Verified |
| Core production acceptance | 🟢 Completed |
| AgenC Gateway security | 🟢 Accepted |
| Gateway authorization | 🟢 Verified |
| Private draft isolation | 🟢 Verified |
| Gateway resource protection | 🟢 Verified |
| Gateway notification recovery | 🟢 Verified |
| Gateway database reconciliation | 🟢 Verified |
| Integrated production acceptance | 🟢 Completed |
| Treasury wallet designation | 🟢 Previously established |
| Initial permanent liquidity lock | 🟢 Previously completed |
| Fee Key NFT security procedures | 🟡 Pending validation |
| Actual fee harvesting | 🟡 Pending validation |
| Solana RSS availability | 🟡 Non-blocking maintenance |
| Pump.fun integration security | ⚪ Planned |
| PumpSwap integration security | ⚪ Planned |
| On-Chain Utility security | ⚪ Planned |
| Membership payment verification | ⚪ Planned |
| Membership entitlement protection | ⚪ Planned |
| LP valuation engine | ⚪ Planned |
| Treasury revenue accounting | ⚪ Planned |
| ALB3RT buyback & burn controls | ⚪ Planned |
| Cloud infrastructure security | ⚪ Planned |
| RPG economy security | ⚪ Planned |
| ASCENSION Armory security | ⚪ Planned |
| Independent security audit | ⚪ Not completed |
| Economic protocol | 🔴 Locked |
| Destructive maintenance | 🔴 Locked |
| Production payments | 🔴 Disabled |
| Treasury automation | 🔴 Disabled |
| RPG gameplay protocol | 🔴 Locked |

### Validation Boundaries

- The accepted baseline covers implemented Core and AgenC Gateway infrastructure.
- Ten Core functional commands were manually exercised during the original Core acceptance.
- All eight final Gateway commands completed manual functional acceptance.
- The integrated contract contains 24 global command registrations.
- The eight Gateway subcommands provide a total of 31 executable slash functionalities alongside the original Core commands.
- Normal production startup and shutdown were verified.
- Forced shutdown behavior was evaluated through controlled fixtures.
- Interrupted intelligence delivery recovery was evaluated through controlled fixtures.
- Message reconciliation remains bounded by available history where applicable.
- Ambiguous deliveries are not automatically resent.
- Cross-system delivery atomicity is not guaranteed.
- External provider availability remains variable.
- Final acceptance recorded a successful local production startup.
- Continuous cloud-hosted availability has not yet been established.
- Payment execution, automated treasury operations, and RPG gameplay remain disabled.

Production acceptance does not constitute an independent security audit or guarantee the absence of vulnerabilities.

### Security Development Progress

```mermaid
flowchart TD
    A["SECURITY & ENVIRONMENT<br/>COMPLETE"]
    B["CORE INFRASTRUCTURE<br/>ACCEPTED"]
    C["CRYPTO INTELLIGENCE<br/>ACCEPTED"]
    D["AGENC GATEWAY<br/>ACCEPTED"]
    E["VERIFIED INTEGRATED BASELINE"]

    F["ON-CHAIN UTILITY SECURITY"]
    G["MEMBERSHIP & ECONOMIC SECURITY"]
    H["CLOUD INFRASTRUCTURE SECURITY"]
    I["ASCENSION RPG SECURITY"]
    J["COMPLETE ASCENSION ACCEPTANCE"]

    A --> B --> C --> D --> E

    E -.-> F
    F -.-> G
    F -.-> H

    H -.-> I

    G -.-> J
    I -.-> J

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014,stroke-width:2px;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8,stroke-width:2px;
    classDef future fill:#101014,stroke:#92949D,color:#E5D6B8,stroke-dasharray:5 5;

    class A,B,C,D gold;
    class E crimson;
    class F,G,H,I,J future;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

Security requirements will continue to evolve as new capabilities are introduced.

---

## ◈ 17 // Project Independence

ASCENSION is an independent community project built around the AgenC and Solana ecosystems.

The future ASCENSION RPG is envisioned as an original futuristic role-playing universe inspired by AgenC lore.

ASCENSION is not an official AgenC product and does not claim official endorsement, partnership, or authorization from external ecosystem projects.

This security policy applies to ASCENSION and does not represent the official policies of AgenC, Solana, Pump.fun, PumpSwap, Raydium, Discord, or other external services.

Future capabilities remain subject to development, technical feasibility, security validation, infrastructure availability, and production acceptance.

Participation does not establish an investment agreement or guarantee financial returns.

---

## ◈ 18 // On-Chain Utility Security

<div align="center">

![Utility](https://img.shields.io/badge/ON_CHAIN_UTILITY-NEXT_STAGE-B49A70?style=for-the-badge&labelColor=101014)
![Access](https://img.shields.io/badge/INITIAL_ARCHITECTURE-READ_ONLY-92949D?style=for-the-badge&labelColor=101014)

</div>

On-Chain Utility is the next major ASCENSION development stage.

The initial implementation will prioritize supported Pump.fun, PumpSwap, and Solana ecosystem information through non-custodial, read-only intelligence workflows.

### Planned Security Boundaries

- Supported data interfaces.
- Read-only blockchain interaction.
- Public information discovery.
- Verified token mint identification.
- Independent source validation where feasible.
- Explicit observation timestamps.
- Historical data disclosure.
- Controlled request budgets.
- Provider failure isolation.
- Resource consumption limits.
- Untrusted metadata sanitization.
- External link verification.
- Controlled Discord publication.

### Radar

Radar is intended to provide token discovery and ecosystem monitoring.

Potential observations include:

- Public token launches.
- Bonding curve activity.
- Token graduation.
- Trading activity.
- Liquidity observations.
- Ecosystem narratives.

Security requirements include:

- Token identity verification.
- Duplicate event protection.
- Source provenance.
- Market data freshness.
- Publication rate controls.
- Unverified claim disclosure.

Detection of token activity does not establish token legitimacy or investment suitability.

### Sentinel

Sentinel is intended to provide observable on-chain risk indicators.

Potential observations include:

- Token mint authority information.
- Freeze authority information.
- Available supply data.
- Holder concentration.
- Liquidity characteristics.
- Market activity anomalies.
- Other supported public security indicators.

Sentinel must distinguish observed data from analytical interpretation.

Missing or unavailable information must remain explicitly identified.

Risk indicators must not be presented as definitive proof that a token is safe, fraudulent, or suitable for investment.

### Intelligence Reports

Intelligence Reports will consolidate relevant ecosystem observations into structured informational reports.

Security requirements include:

- Source attribution.
- Observation timestamps.
- Data freshness disclosure.
- Separation of fact and interpretation.
- Duplicate report prevention.
- Publication budget enforcement.
- Controlled historical comparisons.

### Provider Cost Protection

Future On-Chain Utility infrastructure must include:

- Request rate limits.
- Predictable query budgets.
- Controlled concurrency.
- Cache protection.
- Monitoring of API consumption.
- Cost threshold notifications.
- Provider failure isolation.
- Controlled suspension of expensive operations.
- Protection against abusive user requests.

Limited or exhausted free API quotas must not result in uncontrolled infrastructure spending.

### Prohibited Initial Capabilities

The initial On-Chain Utility release will not automatically:

- Purchase tokens.
- Sell tokens.
- Execute trades.
- Create tokens.
- Transfer user assets.
- Connect to private user wallets.
- Sign transactions.
- Execute treasury transactions.
- Perform automated buybacks or burns.

Any future transactional capability requires independent development, authorization, and security acceptance.

> [!IMPORTANT]
> On-Chain Utility is intended to provide information and practical ecosystem intelligence, not guaranteed trading signals or investment outcomes.

---

## ◈ 19 // Cloud Infrastructure Security

<div align="center">

![Cloud](https://img.shields.io/badge/CLOUD_DEPLOYMENT-PLANNED-92949D?style=for-the-badge&labelColor=101014)
![Isolation](https://img.shields.io/badge/PRODUCTION-ISOLATED-B49A70?style=for-the-badge&labelColor=101014)

</div>

ASCENSION intends to migrate its accepted local production application to dedicated cloud infrastructure following acceptance of the initial Pump.fun and On-Chain Utility release.

Cloud deployment will precede focused ASCENSION RPG development.

### Environment Separation

```mermaid
flowchart TD
    A["LOCAL DEVELOPMENT"]
    B["ISOLATED TEST ENVIRONMENT"]
    C["SECURITY & FUNCTIONAL ACCEPTANCE"]
    D{"DEPLOYMENT AUTHORIZED?"}
    E["CLOUD PRODUCTION"]
    F["MONITORING & BACKUPS"]
    G["CONTROLLED RECOVERY"]
    H["REJECT OR REVISE"]

    A --> B --> C --> D
    D -->|Yes| E --> F
    F --> G
    G --> E
    D -->|No| H --> A

    classDef gold fill:#B49A70,stroke:#E5D6B8,color:#101014,stroke-width:2px;
    classDef dark fill:#101014,stroke:#B49A70,color:#E5D6B8;
    classDef crimson fill:#651C2C,stroke:#B49A70,color:#E5D6B8;
    classDef titanium fill:#92949D,stroke:#E5D6B8,color:#101014;

    class A,E gold;
    class B,C,F,G dark;
    class D crimson;
    class H titanium;

    linkStyle default stroke:#B49A70,stroke-width:1.5px;
```

### Required Cloud Controls

- Dedicated production service account.
- Restricted administrative access.
- Secure SSH authentication.
- Firewall and network access controls.
- Least-privilege service execution.
- Protected environment credentials.
- Isolated production storage.
- Controlled application dependencies.
- Verified service supervision.
- Resource utilization monitoring.
- Infrastructure cost monitoring.
- Protected and recoverable backups.
- Controlled security updates.
- Documented incident response.
- Verified rollback procedures.

### Migration Integrity

The migration process must verify:

- Accepted production source integrity.
- Complete database migration.
- Logical record preservation.
- Secure credential transfer.
- Correct runtime configuration.
- Exact command contract preservation.
- External provider compatibility.
- Existing protocol lock preservation.
- Private draft ownership preservation.
- Persistent intelligence state preservation.
- Controlled source environment shutdown.
- Prevention of duplicate production instances.
- Successful cloud startup and functional acceptance.

The local development environment must remain independent from cloud production.

Development changes must not automatically modify the active production service.

### Backup & Recovery

Cloud backup procedures must address:

- Database recovery.
- Application source recovery.
- Configuration recovery.
- Credential recovery procedures.
- Persistent notification recovery.
- Membership data recovery when implemented.
- RPG state recovery when implemented.
- Backup access restrictions.
- Backup integrity verification.
- Recovery testing.

Cloud deployment remains planned.

Continuous service availability will only become an operational objective of the accepted cloud environment after migration and validation.

---

## ◈ 20 // ASCENSION RPG Security

<div align="center">

![RPG](https://img.shields.io/badge/ASCENSION_RPG-PLANNED-651C2C?style=for-the-badge&labelColor=101014)
![Lore](https://img.shields.io/badge/UNIVERSE-AGENC_INSPIRED-B49A70?style=for-the-badge&labelColor=101014)

</div>

ASCENSION RPG is planned as an original futuristic role-playing universe inspired by AgenC lore.

The gameplay architecture will introduce persistent agents, progression, specialization, contracts, combat, equipment, and seasonal operations.

### Character Integrity

Future character systems must protect:

- Agent ownership.
- Character initialization.
- Progression records.
- Agent ranks.
- Specialization assignments.
- XP accumulation.
- Persistent gameplay state.
- Unauthorized progression modification.

### Contract & Combat Integrity

Future gameplay systems must enforce:

- Authorized contract participation.
- Contract completion conditions.
- Controlled reward eligibility.
- Persistent combat outcomes.
- Duplicate reward prevention.
- Cooldown enforcement.
- Concurrent action protection.
- Exploit and abuse prevention.
- Transactional gameplay state updates.

### ASCENSION Armory Security

The ASCENSION Armory will operate as a separate internal RPG equipment and commercial system.

Its security requirements include:

- Verified item ownership.
- Controlled inventory changes.
- Duplicate item prevention.
- Authorized commercial fulfillment.
- Equipment state validation.
- Cosmetic item integrity.
- Persistent inventory recovery.
- Protected administrative adjustments.

ASCENSION Armory must remain separate from the external AgenC Marketplace.

### Gameplay Economy Separation

Internal gameplay resources must not be automatically convertible into:

- SOL.
- ALB3RT.
- AGENC.
- LP tokens.
- Treasury assets.
- Guaranteed monetary rewards.

Any future externally funded reward mechanism requires independent authorization, sufficient available resources, verifiable eligibility, and production acceptance.

### RPG Production Boundary

RPG development will follow the initial On-Chain Utility release and cloud production migration.

Gameplay and economic activation remain independently locked until their respective acceptance requirements are satisfied.

---

## ◈ Related Documentation

<div align="center">

[![Overview](https://img.shields.io/badge/PROJECT-OVERVIEW-B49A70?style=for-the-badge&labelColor=101014)](README.md)
[![Roadmap](https://img.shields.io/badge/DEVELOPMENT-ROADMAP-92949D?style=for-the-badge&labelColor=101014)](ROADMAP.md)
[![Intelligence](https://img.shields.io/badge/CRYPTO-INTELLIGENCE-B49A70?style=for-the-badge&labelColor=101014)](docs/intelligence.md)
[![Gateway](https://img.shields.io/badge/AGENC-GATEWAY-B49A70?style=for-the-badge&labelColor=101014)](docs/agent-gateway.md)
[![RPG](https://img.shields.io/badge/ASCENSION-RPG-651C2C?style=for-the-badge&labelColor=101014)](docs/rpg-universe.md)
[![Economy](https://img.shields.io/badge/SUSTAINABLE_ECONOMY-DOCUMENTATION-B49A70?style=for-the-badge&labelColor=101014)](docs/economy.md)
[![Changelog](https://img.shields.io/badge/DEVELOPMENT-CHANGELOG-651C2C?style=for-the-badge&labelColor=101014)](CHANGELOG.md)
[![Utility](https://img.shields.io/badge/EXPLORE-ON--CHAIN_UTILITY-B49A70?style=for-the-badge&labelColor=101014)](docs/on-chain-utility.md)
[![Report](https://img.shields.io/badge/DEVELOPMENT_REPORT-003-92949D?style=for-the-badge&labelColor=101014)](reports/DEV-REPORT-003.md)

---

### ASCENSION NETWORK

**NETWORK SECURITY COMMAND**

**SEASON 00 // AWAKENING**

*Security is the foundation of autonomous intelligence.*

![Protect](https://img.shields.io/badge/PROTECT-101014?style=for-the-badge)
![Validate](https://img.shields.io/badge/VALIDATE-651C2C?style=for-the-badge)
![Evolve](https://img.shields.io/badge/EVOLVE-B49A70?style=for-the-badge)

</div>
