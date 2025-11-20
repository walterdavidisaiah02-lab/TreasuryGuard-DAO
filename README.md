
# TreasuryGuard-DAO - DAO Treasury Management Contract

A decentralized governance system for managing treasury funds, executing proposals, staking treasury assets, and maintaining weighted DAO membership.

This smart contract is written in **Clarity** for the **Stacks blockchain** and includes mechanisms for secure treasury handling, member-weighted voting, proposal creation, staking through external pool contracts, and role-based administration.

---

## ✨ Features

### **🗳️ Proposal System**

* DAO members can create proposals requesting treasury funds.
* Each proposal includes:

  * Title
  * Description
  * Requested amount
  * Recipient address
  * Voting start block
  * Yes/No vote counts
* Automatic expiration based on `VOTING_PERIOD`.

---

### **📊 Weighted Voting**

* Every member has a voting weight (`MIN_MEMBER_WEIGHT` → `MAX_MEMBER_WEIGHT`).
* Votes count proportionally to member weight.
* A member may vote **once per proposal**.
* Voting ends when:

  * The proposal expires, or
  * It is executed early.

---

### **💰 Treasury Management**

* DAO funds are stored in the contract’s STX balance.
* Proposals can request treasury transfers.
* Execution requires:

  * Active proposal
  * Yes-votes > No-votes
  * Sufficient treasury balance

Transfers are executed via `stx-transfer?` inside an `as-contract` call.

---

### **📈 Staking Integration**

The contract supports staking treasury funds into external pool contracts implementing:

```
staking-pool-trait:
  stake(uint) → (response bool uint)
  unstake(uint) → (response bool uint)
  get-staked-balance(principal) → (response uint uint)
```

Only the DAO owner can stake/unstake treasury funds.

---

### **👥 Membership Management**

* DAO owner can:

  * Add members
  * Assign and update voting weights
* Voting weight determines how influential a member's vote is.

---

### **🛡️ Governance Controls**

* DAO owner can:

  * Add members
  * Update weights
  * Stake/unstake treasury funds
  * Change DAO ownership
* Ownership transitions are protected by validation checks.

---

## 🔧 Settings & Constants

| Constant              | Description                                         |
| --------------------- | --------------------------------------------------- |
| `VOTING_PERIOD`       | Blocks a proposal remains open (default: ~24 hours) |
| `MIN_PROPOSAL_AMOUNT` | Minimum STX a proposal can request                  |
| `MAX_MEMBER_WEIGHT`   | Upper bound on voting weight                        |
| `MIN_MEMBER_WEIGHT`   | Lower bound on voting weight                        |

The contract includes an extensive error set (`ERR-NOT-AUTHORIZED`, `ERR-INVALID-TITLE`, etc.) ensuring robust transaction validation.

---

## 📚 Contract Structure

```
/src
└── dao-treasury.clar
```

### Major components:

#### **Maps**

* `proposals` – Stores proposal records
* `votes` – Tracks whether a member voted on a proposal
* `member-weights` – Maps members to their voting weight

#### **Data Variables**

* `proposal-count`
* `dao-owner`
* `total-members`

#### **Public Functions**

* `add-member`
* `update-member-weight`
* `create-proposal`
* `vote`
* `execute-proposal`
* `stake-treasury-funds`
* `unstake-treasury-funds`
* `change-owner`

#### **Read-Only**

* `get-proposal`
* `get-member-weight`
* `has-voted`

---

## 🧪 Testing Recommendations

You should test the following scenarios:

### Proposal Lifecycle

* Creating proposals with valid/invalid fields
* Voting with different weights
* Preventing duplicate votes
* Executing proposals before/after expiration
* Execution when not enough treasury funds exist

### Membership

* Adding members
* Updating voting weights
* Access control (only owner can modify members)

### Treasury Behavior

* Transfers triggered by proposals
* Staking/unstaking funds
* Treasury balance before/after execution

### Ownership

* Ownership transfer
* Access revocation for previous owner

---

## 🚀 Deployment

1. Deploy the contract via **Stacks CLI**, **Hiro Wallet**, or **Stacks Explorer**.
2. Ensure STX is sent to the contract address (treasury funding).
3. Add DAO members with weights.
4. Begin governance operations (create proposals, vote, execute, stake, etc.).

---

