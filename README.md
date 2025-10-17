# 🟧 OrangeProtocol - Sovereign Bitcoin Governance

**OrangeProtocol** is a decentralized autonomous organization (DAO) built on the **Stacks blockchain** to empower sovereign, Bitcoin-native governance. It provides a robust, trust-minimized framework for managing proposals, distributing investment returns, and governing Bitcoin Layer 2 ecosystems in a democratic and transparent manner.

---

## 🔶 System Overview

OrangeProtocol enables decentralized community-driven governance by leveraging **STX-based voting power** and trustless smart contract execution. It supports a full proposal lifecycle: from creation and validation to execution, funding, and return distribution — with advanced safety and flexibility through delegation and emergency mechanisms.

Key Goals:

* **Decentralized Control**: Governance without intermediaries
* **Secure Treasury Management**: Transparent, auditable fund allocation
* **Flexible Participation**: Delegation, dynamic quorum, emergency control
* **Bitcoin-Aligned**: Govern Bitcoin-native infrastructure with Bitcoin ethos

---

## 🏗️ Contract Architecture

| Module                    | Responsibility                                                  |
| ------------------------- | --------------------------------------------------------------- |
| **Members**               | Tracks contributors, voting power, and governance participation |
| **Proposals**             | Manages proposal lifecycle with validation, voting, execution   |
| **Votes**                 | Records support/opposition votes and prevents double-voting     |
| **Delegation**            | Enables vote delegation with expiry logic                       |
| **Emergency Controls**    | Emergency pause, admin assignment                               |
| **Return Pools**          | Distributes investment returns proportionally to contributors   |
| **Governance Parameters** | Configurable system thresholds, timeouts, and fees              |

---

## 🔁 Governance Flow

```mermaid
flowchart TD
    A[Member Joins DAO] --> B[Earns Voting Power via Contributions]
    B --> C[Creates Proposal]
    B --> D[Delegates Votes]
    C --> E[Proposal Validated & Fee Paid]
    E --> F[Voting Period Begins]
    F --> G{Quorum Reached?}
    G -- Yes --> H[Proposal Executed]
    H --> I[Funds Transferred to Target]
    I --> J[Return Pool Created]
    J --> K[Members Claim Returns]
    G -- No --> L[Proposal Fails]
```

---

## 🧱 Key Features

* ✅ **Bitcoin-native Governance** via STX-based voting
* 🔁 **Dynamic Delegation** with expiration and partial delegation
* 🚨 **Emergency Controls** with toggle and admin roles
* 🧠 **Configurable Parameters** for proposal fees, quorums, timelocks, etc.
* 💸 **Treasury Fund Management** with multi-tier proposal validations
* 📈 **Return Distribution** to members based on contribution and participation
* 🔍 **Auditability** through transparent storage maps and event logs

---

## 📦 Core Data Structures

### Members

```clarity
{
  voting-power: uint,
  joined-block: uint,
  total-contributed: uint,
  last-withdrawal: uint
}
```

### Proposals

```clarity
{
  id: uint,
  proposer: principal,
  title: string,
  description: string,
  amount: uint,
  target: principal,
  start-block: uint,
  end-block: uint,
  yes-votes: uint,
  no-votes: uint,
  status: "active" | "executed" | "failed",
  executed: bool
}
```

### Return Pools

```clarity
{
  total-amount: uint,
  distributed-amount: uint,
  distribution-start: uint,
  distribution-end: uint,
  claims: list(200, principal)
}
```

---

## 🛡️ Security & Admin Controls

* **Emergency Pause**: Temporarily disable protocol operations via authorized emergency admins.
* **Super Majority Threshold**: Protects against malicious majority via configurable super-majority requirement.
* **Proposal Fee**: Reduces spam and malicious proposal flooding.

---

## ⚙️ Configurable Governance Parameters

These can be adjusted by the `dao-admin` for flexibility as the DAO evolves:

* `proposal-fee`: Minimum fee to create a proposal (e.g., `0.1 STX`)
* `min-proposal-amount`: Minimum fund allocation
* `max-proposal-amount`: Cap on treasury usage
* `voting-delay`: Delay after proposal before voting starts
* `voting-period`: Duration of voting window
* `timelock-period`: Delay before executed proposal takes effect
* `quorum-threshold`: Required participation (in basis points)
* `super-majority`: Higher threshold for critical proposals

---

## ✅ Getting Started (Testnet)

### Deployment

Deploy the contract via Clarinet or directly using Stacks CLI:

```bash
clarinet deploy
```

### Interaction Examples

#### Create Proposal

```bash
contract-call --function create-proposal ...
```

#### Vote on Proposal

```bash
contract-call --function vote ...
```

#### Claim Investment Returns

```bash
contract-call --function claim-returns ...
```

---

## 🔍 Read-Only Queries

| Function             | Description                                        |
| -------------------- | -------------------------------------------------- |
| `get-member-info`    | View voting power, joined block, and contributions |
| `get-proposal-by-id` | Retrieve full proposal metadata                    |
| `get-vote`           | Check how a member voted on a proposal             |
| `get-return-pool`    | View status of investment return pool              |
| `get-delegation`     | Get delegate and delegated amount                  |
| `get-dao-parameters` | View active governance configuration               |

---

## 📌 Error Codes

| Code   | Meaning              |
| ------ | -------------------- |
| `u100` | Not Authorized       |
| `u101` | Already Voted        |
| `u102` | Proposal Expired     |
| `u103` | Insufficient Funds   |
| `u104` | Invalid Amount       |
| `u105` | Proposal Not Active  |
| `u106` | Quorum Not Reached   |
| `u110` | No Delegate Set      |
| `u111` | Invalid Delegate     |
| `u112` | Emergency Active     |
| `u113` | Not in Emergency     |
| `u114` | Invalid Parameter    |
| `u115` | No Returns Available |

---

## 🧪 Testing & Simulation

Run unit and integration tests with [Clarinet](https://docs.hiro.so/clarinet):

```bash
clarinet test
```

You can simulate voting scenarios, return distributions, emergency state toggles, and parameter updates.

---

## 🔐 Security Considerations

* Delegation and expiry dates are validated to prevent vote manipulation.
* Emergency controls are restricted to specific roles.
* Proposal creation and execution are bounded by treasury funds and quorum rules.
* Return pools ensure proportional and one-time claim enforcement.

---

## 📄 License

MIT License © 2025 OrangeProtocol Contributors
