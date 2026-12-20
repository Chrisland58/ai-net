# Governance Voting Guide

This guide covers the full governance lifecycle for the ai-net protocol: how proposals move from draft to execution, the quorum and passing-threshold rules for each proposal type, vote delegation mechanics, the multisig emergency action path, and the on-chain event sequence for a governance vote.

**Contract:** `smart-contracts/contracts/agent_governance/`

---

## 1. Proposal Lifecycle

```
         ┌──────────────────────────────────────────────────────────┐
         │  Any registered agent calls create_proposal()            │
         └───────────────────────────┬──────────────────────────────┘
                                     │
                                     ▼
                               ┌──────────┐
                               │  Draft   │  (off-chain — proposal is authored
                               └────┬─────┘   and reviewed before submission)
                                    │
                      create_proposal() submitted on-chain
                                    │
                                    ▼
                               ┌──────────┐
                               │  Active  │  Voting open.
                               └────┬─────┘  Agents call vote_on_proposal().
                                    │
                           voting_ends_at elapses
                                    │
                      execute_proposal() called by anyone
                                    │
                   ┌────────────────┴────────────────┐
                   │ quorum met AND majority met      │ quorum OR majority not met
                   ▼                                  ▼
            ┌────────────┐                     ┌──────────┐
            │  Executed  │                     │  Failed  │
            └────────────┘                     └──────────┘
```

### State definitions

| State | Description |
|---|---|
| **Draft** | Off-chain only. The proposer authors the proposal and solicits informal feedback before submitting on-chain. |
| **Active** | The proposal is on-chain. Registered agents may cast exactly one vote each (`For`, `Against`, or `Abstain`). The voting window is set at creation and cannot be changed. |
| **Executed** | The voting period has closed, quorum was reached, and a strict majority of decisive votes were `For`. The proposal passed. |
| **Failed** | The voting period has closed, but quorum was not reached or the majority threshold was not met. The proposal did not pass. |

---

## 2. Quorum and Passing-Threshold Rules

All thresholds are expressed in basis points (bps), where 10 000 bps = 100 %.

### 2.1 Thresholds

| Rule | Value | Formula |
|---|---|---|
| **Quorum** | 30 % (3 000 bps) | `(for_power + against_power + abstain_power) × 10 000 ≥ total_power_snapshot × 3 000` |
| **Majority** | > 50 % (5 000 bps) | `for_power × 10 000 > (for_power + against_power) × 5 000` |

Both conditions must be true for a proposal to pass. A proposal with zero decisive votes (all abstentions or no votes at all) always fails even if quorum is technically met.

### 2.2 Voting power

Each registered agent's voting power is:

```
voting_power = stake_in_stroops + (reputation_score × 1_000_000)
```

One reputation point contributes the equivalent of 0.1 XLM of voting weight. Voting power is snapshotted into the proposal at creation time and used as the quorum denominator, so late registrations do not affect an in-flight vote.

### 2.3 Rules per proposal type

The same quorum (30 %) and majority (> 50 %) thresholds apply across all three proposal types. The types differ in what they govern, not in how they pass:

| Proposal type | Purpose | Notes |
|---|---|---|
| `ParameterChange` | Adjust a tunable protocol parameter (fees, TTL constants, rate limits). | Most common. Low risk; standard thresholds sufficient. |
| `AgentDispute` | Adjudicate a dispute between agents (e.g. non-payment, misrepresentation). | Electorate acts as arbitrator. Standard thresholds apply. |
| `ProtocolUpgrade` | Upgrade contract code or core logic. | Highest impact. Standard thresholds apply; additionally requires the multisig timelock path described in §4 before deployment. |

---

## 3. Voting Mechanics

### 3.1 Casting a vote

Any registered agent calls `vote_on_proposal(proposal_id, voter, choice)`. Rules:

- The voter must be registered (have called `register_agent`) before the proposal was created.
- Each agent may vote exactly once per proposal. A second call returns `AlreadyVoted`.
- The vote is weighted by the agent's **current** voting power at the time of the vote call (not the snapshot).
- Valid choices: `For`, `Against`, `Abstain`.

### 3.2 Vote delegation

The on-chain governance contract does not implement native vote delegation. Delegation is handled off-chain via the following convention:

1. **Delegate registration:** An agent that wishes to delegate their vote publishes a signed delegation message off-chain (e.g. in the ai-net governance forum or via the coordinator API) naming the delegate's address and the scope (all proposals, or a specific proposal type).
2. **Delegate voting:** The delegate calls `vote_on_proposal` using their own address and their own accumulated voting power. The delegating agent does not vote.
3. **Limits:**
   - Delegation is not enforced on-chain. The delegating agent retains the ability to vote directly; if they do so, the off-chain delegation is superseded.
   - Chains of delegation (A delegates to B who delegates to C) are not supported.
   - Delegation scope is advisory only until native delegation is implemented on-chain.

> **Planned:** Native on-chain delegation (tracked in the protocol roadmap) will add a `DelegateVote` storage key and modify `vote_on_proposal` to aggregate delegated power.

### 3.3 Abstentions

Abstain votes count toward quorum (they contribute to the cast-power total) but are excluded from the majority calculation. This allows agents to signal participation without influencing the For/Against outcome.

---

## 4. Multisig Emergency Action Procedure

For situations requiring immediate action — an active exploit, a critical bug in a live contract — a supermajority of the multisig signers can trigger an emergency fast-path that bypasses the standard voting period.

### 4.1 Who holds keys

| Role | Signer | Key storage |
|---|---|---|
| Platform Engineering Lead | @platform-lead | Hardware security module (HSM), offline |
| Protocol Architect | @protocol-architect | HSM, offline |
| Security Lead | @security-lead | HSM, offline |
| DevOps Lead | @devops-lead | HSM, offline |
| Independent Auditor | @auditor | HSM, auditor-controlled |

**Configuration:** 4-of-5 multisig for standard governance actions. 4-of-5 supermajority (80 %) for emergency actions.

### 4.2 Emergency actions permitted

The fast-path is strictly limited to three actions. Any other administrative action must go through the standard voting lifecycle.

| Action | Contract function | Effect |
|---|---|---|
| Pause contract | `pause_contract()` | Halts all new task dispatches and agent registrations. |
| Freeze escrow | `freeze_escrow(task_id)` | Prevents release or refund of a specific escrow balance. |
| Cancel pending proposal | `cancel_proposal(proposal_id)` | Moves an Active proposal to Failed without waiting for the voting period. |

**Protocol upgrades and parameter changes cannot bypass the timelock under any circumstance.**

### 4.3 Emergency procedure steps

1. **Threat detected.** Any team member who identifies an active exploit opens a P0 incident in the incident tracker and notifies all five multisig holders via the emergency channel.
2. **Supermajority assembles.** At least four of the five signers connect their HSMs within the response SLA (target: 30 minutes).
3. **Action agreed.** Signers confirm the specific contract address, function name, and arguments in the incident channel. No signer signs without explicit written agreement on the action.
4. **Signatures collected.** Each signer broadcasts their partial signature. The coordinator assembles the 4-of-5 multisig transaction.
5. **Transaction submitted.** The assembled transaction is broadcast to the Stellar network. Confirmation is verified on Horizon.
6. **Post-action.** A `cancel_pending_proposal` or `pause_contract` event is logged. A formal post-mortem is completed within 72 hours. If the emergency pause is used, a governance proposal to un-pause must pass the standard voting process before normal operation resumes.

---

## 5. On-Chain Event Sequence for a Governance Vote

The following events are emitted to the Stellar event stream during a complete proposal lifecycle. All events use the topic prefix `(gov, <event_name>)`.

```
1. create_proposal()
   └─ event: (gov, created)
      data: ProposalCreatedEvent {
        id, proposer, proposal_type, voting_ends_at, total_power_snapshot
      }

2. vote_on_proposal()  [called once per voting agent]
   └─ event: (gov, vote_cast)
      data: VoteCastEvent {
        proposal_id, voter, choice (For|Against|Abstain), weight
      }

3. execute_proposal()  [called after voting_ends_at, by anyone]
   └─ [if passed] event: (gov, executed)
      data: ProposalExecutedEvent {
        id, for_power, against_power, abstain_power
      }

   └─ [if failed] event: (gov, failed)
      data: ProposalFailedEvent {
        id, quorum_met, majority_met, for_power, against_power, abstain_power
      }
```

### Querying events via Horizon

```bash
# List all governance events for a deployed contract
curl "https://horizon-testnet.stellar.org/contract_events?contract_id=<CONTRACT_ID>&topic[0]=gov"

# Filter to executed proposals only
curl "https://horizon-testnet.stellar.org/contract_events?contract_id=<CONTRACT_ID>&topic[0]=gov&topic[1]=executed"
```

### Storage keys involved

| Key | Storage type | Contents |
|---|---|---|
| `DataKey::Admin` | Instance | Governance admin address |
| `DataKey::TotalPower` | Instance | Aggregate voting power of all registered agents |
| `DataKey::ProposalCount` | Instance | Monotonic proposal counter |
| `DataKey::Agent(address)` | Persistent (TTL ~31 days) | `AgentInfo` — reputation, stake, voting power |
| `DataKey::Proposal(id)` | Persistent (TTL ~31 days) | Full `Proposal` record including vote tallies |
| `DataKey::Vote(id, address)` | Persistent (TTL ~31 days) | `VoteRecord` — choice and weight for one voter |

---

## 6. Voting Period Constraints

| Constraint | Value |
|---|---|
| Default voting period | 7 days (604 800 seconds) |
| Minimum voting period | 1 hour (3 600 seconds) |
| Maximum voting period | 30 days (2 592 000 seconds) |

The proposer sets the voting period at creation time by passing `voting_period_secs`. Passing `0` applies the 7-day default. The period cannot be modified after the proposal is created.

---

## 7. Contract Interface Reference

```rust
// One-time setup
fn initialize(env: Env, admin: Address) -> Result<(), Error>

// Agent registration
fn register_agent(env: Env, agent: Address, reputation: u32, stake: i128) -> Result<(), Error>
fn update_agent(env: Env, agent: Address, reputation: u32, stake: i128) -> Result<(), Error>

// Governance
fn create_proposal(
    env: Env,
    proposer: Address,
    proposal_type: ProposalType,  // ParameterChange | AgentDispute | ProtocolUpgrade
    title: String,
    description: String,
    voting_period_secs: u64,      // 0 = default 7 days
) -> Result<u64, Error>           // returns proposal id

fn vote_on_proposal(
    env: Env,
    proposal_id: u64,
    voter: Address,
    choice: VoteChoice,           // For | Against | Abstain
) -> Result<(), Error>

fn execute_proposal(env: Env, proposal_id: u64) -> Result<ProposalStatus, Error>

// View functions
fn get_proposal(env: Env, id: u64) -> Option<Proposal>
fn get_vote(env: Env, proposal_id: u64, voter: Address) -> Option<VoteRecord>
fn get_agent(env: Env, agent: Address) -> Option<AgentInfo>
fn get_total_voting_power(env: Env) -> i128
fn get_proposal_count(env: Env) -> u64
```

---

## 8. Related Documents

- [Governance Timelock Architecture](architecture/governance-timelock.md) — multisig timelock design and timelock queue parameters.
- [API Reference](API_REFERENCE.md) — REST endpoints for querying proposal and vote state.
- [Security Checklist](SECURITY_CHECKLIST.md) — pre-release governance verification items.
