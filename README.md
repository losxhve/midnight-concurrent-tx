# Bounty #301 — Concurrent Transactions on Midnight

> **UTXO Race Conditions & Workarounds on the Midnight Blockchain**
>
> Tier: 2 | Reward: $500–700 | Length: 2,500–3,500 words

---

## Table of Contents

1. [Introduction](#introduction)
2. [The UTXO Model vs. the Account Model](#the-utxo-model-vs-the-account-model)
3. [Why Concurrent Transactions Fail in UTXO](#why-concurrent-transactions-fail-in-utxo)
4. [Race Condition Anatomy](#race-condition-anatomy)
5. [Nonce Management Strategies](#nonce-management-strategies)
6. [Application-Level Queue & Retry Logic](#application-level-queue--retry-logic)
7. [Indexer Consistency](#indexer-consistency)
8. [Compact Contract: `concurrent-tx.compact`](#compact-contract-concurrent-txcompact)
9. [Test Harness & Walkthrough](#test-harness--walkthrough)
10. [Best Practices Checklist](#best-practices-checklist)
11. [Further Reading](#further-reading)

---

## Introduction

Concurrent transactions — two or more transactions sent from the same wallet in rapid succession — are a well-known pain point in UTXO-based blockchains. Unlike Ethereum's account model, where a mempool simply orders transactions by nonce, the UTXO model introduces an extra dimension of complexity: **box consumption conflicts**.

This tutorial explains the root cause of concurrent transaction failures on Midnight, demonstrates the race condition with a minimal Compact contract, and walks through production-ready workarounds including nonce management, application-level queuing, and indexer consistency checks.

**Target audience:** Smart-contract developers migrating from EVM chains, dApp backend engineers, and anyone building high-throughput applications on Midnight.

---

## The UTXO Model vs. the Account Model

### Account Model (Ethereum-style)

- State is a global mapping of `address -> (balance, nonce, storage)`
- Transactions are executed sequentially against a single global state
- Concurrent sends from the same address fail because the nonce must be strictly incrementing
- **Race condition surface:** minimal — the protocol enforces ordering

### UTXO Model (Midnight / Cardano / Bitcoin-style)

- State is a set of **boxes** (unspent transaction outputs). Each box has a unique `BoxId`
- A transaction consumes one or more boxes as inputs and creates new boxes as outputs
- Two transactions from the same wallet can reference the **same box** as input
- Only the first transaction to be confirmed "spends" the box; the second becomes **invalid**
- **Race condition surface:** inherent — boxes exist independently; the wallet or dApp must manage them

### Midnight's Hybrid Approach

Midnight combines UTXO-based data boxes with ZK-powered privacy. Public (non-shielded) boxes behave like standard UTXO boxes for concurrency purposes. Shielded boxes add ZK-range-proof and nullifier logic on top of the same UTXO substrate.

---

## Why Concurrent Transactions Fail in UTXO

Consider a wallet with a single UTXO box worth 1000 MID. Two transactions are submitted nearly simultaneously:

| Tx | Action | Input Box | Output Box |
|----|--------|-----------|------------|
| A  | Send 300 MID to Alice | Box #1000 | Box #700 (change) + Box #300 (to Alice) |
| B  | Send 200 MID to Bob  | Box #1000 | Box #800 (change) + Box #200 (to Bob) |

Both transactions reference **Box #1000** as the input. The blockchain processes them in some order:

1. **Tx A confirmed.** Box #1000 is consumed. Box #700 and Box #300 are created.
2. **Tx B arrives.** Box #1000 is already spent. **Tx B is rejected.**

The wallet now has 700 MID in Box #700, but Tx B failed. The user must retry with the correct input (Box #700).

### The Real Cost

- **User-facing:** Transactions silently fail. The user sees "pending" then "failed."
- **Developer-facing:** Lost UX, retry logic needed, potential double-spend scares.
- **High-frequency use cases:** Order-book updates, DeFi liquidations, batch airdrops, gaming moves — all break without explicit concurrency handling.

---

## Race Condition Anatomy

Let's dig deeper into the precise moment the race condition occurs.

### Timeline Diagram

```
Wallet State: [Box #1000 (1000 MID)]

Time   Wallet A                  Mempool / Node         Chain
-----  ------------------------  --------------------   ----------------
T0     Build TxA (input=Box1000)
T1     Submit TxA                -> Mempool (pending)
T2     Build TxB (input=Box1000)   (Box1000 still unspent
                                     from node's POV)
T3     Submit TxB                -> Mempool (pending)
T4                              Validate TxA OK         In Block N
T5                              Validate TxB FAIL      (Box1000 spent)
                                Box1000 already consumed
T6     User sees: TxA OK, TxB failed
```

### Why Box Selection Libraries Fail

Many wallet libraries implement a "select the largest UTXO" algorithm. If you call `selectUtxos(amount)` twice concurrently without synchronization:

```javascript
// Pseudocode — RACE CONDITION
async function sendMidnight(from, to, amount) {
  const boxes = await indexer.getUnspentBoxes(from);
  const { inputs, change } = selectUtxos(boxes, amount); // both calls get SAME boxes
  const tx = buildTransaction(inputs, outputs);
  return submitTransaction(tx);
}

// Two concurrent calls:
sendMidnight(wallet, alice, 300);  // selects Box #1000
sendMidnight(wallet, bob, 200);    // ALSO selects Box #1000  ← BUG
```

The selection is **racey** because the indexer hasn't yet seen either transaction.

---

## Nonce Management Strategies

Midnight does not have an implicit account nonce like Ethereum. Instead, the "nonce" is the set of box IDs being consumed. You must manage box consumption explicitly.

### Strategy 1: Sequential Box Selection (Recommended)

Maintain a local queue of boxes. Never select boxes concurrently.

```
Wallet Box Set: {Box #1000, Box #1001, Box #1002}

Queue:
  [1] TxA: send 300 -> lock Box #1000
  [2] TxB: send 200 -> lock Box #1001  (Box #1000 already locked)
  [3] TxC: send 500 -> lock Box #1002  (Box #1000, #1001 locked)

After TxA confirms, release Box #1000, add change box to pool.
```

### Strategy 2: Multi-Input Consolidation

Consolidate small boxes into one large box before sending. On Midnight, you can create a "merge" transaction that combines multiple small boxes into a single large box.

```
Inputs:  [Box #1000 (100), Box #1001 (200), Box #1002 (300)]
Outputs: [Box #2000 (600)]
```

Then all subsequent sends use Box #2000. This reduces the race window to a single-box race, but does not eliminate it.

### Strategy 3: One-Box-Per-Send

For very high-throughput scenarios, pre-create many dedicated boxes:

```
Pre-fund Box #A1 with 100 MID
Pre-fund Box #A2 with 100 MID
...
Pre-fund Box #A100 with 100 MID
```

Each send transaction consumes exactly one dedicated box. No two sends compete for the same input. The downside: you need to pre-compute and fund these boxes, and change management becomes more complex.

### Strategy 4: Daemon-Managed Nonce Counter

Run a local daemon (or singleton service) that issues sequential "nonce tokens" for box selection:

```
Client A: requestNonce(wallet)   -> daemon returns 1
Client B: requestNonce(wallet)   -> daemon returns 2 (blocks until 1 is spent)
Client A: sendTx(selectedBoxes)  -> daemon marks nonce 1 as spent
Client B: sendTx(selectedBoxes)  -> daemon marks nonce 2 as spent
```

This is the most robust approach for multi-process/multi-threaded backends.

---

## Application-Level Queue & Retry Logic

No matter how careful you are, transactions will occasionally fail due to network asynchrony or mempool reordering. A retry layer is essential.

### Queue Architecture

```
                     ┌──────────────┐
  Client A ─────────>│              │
  Client B ─────────>│  Tx Queue    │──> Box Selector ──> Signer ──> Submitter
  Client C ─────────>│  (priority)  │                          │
                     └──────────────┘                          │
                                                               ▼
                                                         Failure Handler
                                                               │
                                                               ▼
                                                         Retry Delay
                                                         (exponential backoff)
```

### Implementation Sketch (TypeScript)

```typescript
interface QueuedTransaction {
  id: string;
  from: string;
  to: string;
  amount: bigint;
  status: 'pending' | 'submitted' | 'confirmed' | 'failed';
  retryCount: number;
  createdAt: Date;
}

class TransactionQueue {
  private queue: QueuedTransaction[] = [];
  private processing = false;
  private maxRetries = 5;

  async enqueue(tx: Omit<QueuedTransaction, 'id' | 'status' | 'retryCount' | 'createdAt'>): Promise<string> {
    const id = crypto.randomUUID();
    this.queue.push({ ...tx, id, status: 'pending', retryCount: 0, createdAt: new Date() });
    if (!this.processing) this.processLoop();
    return id;
  }

  private async processLoop() {
    this.processing = true;
    while (this.queue.length > 0) {
      const tx = this.queue[0];
      try {
        tx.status = 'submitted';
        const txId = await submitTransaction(tx);
        await waitForConfirmation(txId);
        tx.status = 'confirmed';
        this.queue.shift(); // remove from queue
      } catch (err) {
        tx.retryCount++;
        if (tx.retryCount > this.maxRetries) {
          tx.status = 'failed';
          this.queue.shift();
          console.error(`Tx ${tx.id} failed after ${this.maxRetries} retries`);
          continue;
        }
        // Exponential backoff: 1s, 2s, 4s, 8s, 16s
        const delay = Math.pow(2, tx.retryCount - 1) * 1000;
        await sleep(delay);
        // Refetch box set before retry — critical!
        invalidateBoxCache(tx.from);
      }
    }
    this.processing = false;
  }
}
```

### Critical Retry Rule

**Always invalidate the box cache before retrying.** The indexer's view of unspent boxes changes after each attempt. Use the failed transaction's outputs (if partially confirmed) or re-fetch from the indexer.

```typescript
// WRONG — stale box set
async function retryWrong(tx) {
  const boxes = staleBoxCache.get(tx.from); // same boxes that already failed
  // ...
}

// RIGHT — fresh box set
async function retryRight(tx) {
  invalidateBoxCache(tx.from);
  const boxes = await indexer.getUnspentBoxes(tx.from); // fresh
  // ...
}
```

---

## Indexer Consistency

Indexers play a crucial role in concurrent transaction handling. If the indexer is behind the chain tip, your box selection is working with stale data.

### The Consistency Problem

```
Chain Tip: Block 1000
Indexer:   Synced to Block 990

Your app calls getUnspentBoxes(wallet)
  → Returns Box #1000 (still unspent at block 990)
  → You build tx with Box #1000
  → But Box #1000 was already spent in block 995!
  → Transaction rejected ❌
```

### Solutions

#### 1. Wait for Indexer Sync

Before selecting boxes, verify the indexer is caught up:

```typescript
async function getConsistentBoxes(address: string): Promise<Box[]> {
  const chainTip = await node.getChainTip();
  const indexerTip = await indexer.getLastSyncedBlock();

  if (indexerTip < chainTip) {
    // Wait with timeout
    await waitForCondition(
      () => indexer.getLastSyncedBlock() >= chainTip,
      10_000, // timeout ms
      200     // poll interval ms
    );
  }

  return indexer.getUnspentBoxes(address);
}
```

#### 2. Use Confirmation Depth

Don't trust boxes until they have at least `k` confirmations (typically 3–6 blocks):

```typescript
async function getConfirmedBoxes(address: string, minConfirmations = 3): Promise<Box[]> {
  const boxes = await indexer.getUnspentBoxes(address);
  const chainTip = await node.getChainTip();
  return boxes.filter(box => (chainTip - box.confirmedAt) >= minConfirmations);
}
```

#### 3. Optimistic Locking with Fallback

Select boxes optimistically but handle rejection gracefully:

```typescript
async function sendWithOptimisticLock(from, to, amount) {
  let success = false;
  let attempts = 0;

  while (!success && attempts < 3) {
    const boxes = await indexer.getUnspentBoxes(from);
    const selected = selectUtxos(boxes, amount + fee);
    try {
      const txId = await submitAndWait(selected, to, amount);
      return txId;
    } catch (err) {
      if (err.code === 'BOX_ALREADY_SPENT') {
        attempts++;
        await sleep(1000 * attempts); // linear backoff
        continue;
      }
      throw err; // non-retryable error
    }
  }
  throw new Error('Failed to send after 3 optimistic attempts');
}
```

### Indexer Architecture Recommendation

For production dApps on Midnight, run your own indexer instance (not relying on public endpoints):

```
┌─────────┐    ┌─────────────┐    ┌──────────┐
│ Midnight │───>│ Your        │───>│ dApp     │
│ Node     │    │ Indexer     │    │ Backend  │
└─────────┘    │ (DBSync/    │    └──────────┘
               │  custom)    │
               └─────────────┘
                    │
                    ▼
               ┌──────────┐
               │ Postgres │
               │ (your DB)│
               └──────────┘
```

Running your own indexer gives you **immediate consistency**: you know exactly which block your indexer has processed, and you can wait for it to catch up before selecting boxes.

---

## Compact Contract: `concurrent-tx.compact`

The file `contracts/concurrent-tx.compact` implements a minimalist "faucet" that demonstrates the race condition and provides a nonce-locked safe variant.

### Design

Two entry points:

1. **`withdraw_racey`** — the naive implementation that exhibits the race condition
2. **`withdraw_safe`** — nonce-locked variant that prevents concurrent box consumption

### Key Concepts Demonstrated

- Box consumption in UTXO
- How two parallel `withdraw_racey` calls can fail
- How a per-wallet nonce counter eliminates the race
- The `NonceBox` pattern — a single box that serializes access per wallet

### Building the Contract

```bash
# Prerequisites: Midnight Compact compiler
compactc contracts/concurrent-tx.compact -o build/concurrent-tx.json
```

### Deploying

```bash
# Using Midnight CLI (simplified)
midnight deploy build/concurrent-tx.json \
  --from $FAUCET_ADDRESS \
  --network testnet
```

---

## Test Harness & Walkthrough

### Prerequisites

- Node.js 20+
- `@midnight-xyz/sdk` installed
- A funded testnet wallet

### Step 1: Reproduce the Race

```bash
node test/race-test.js
```

This script sends 10 concurrent `withdraw_racey` calls. Expect 3–7 to fail depending on network latency.

### Step 2: Fix with the Safe Variant

```bash
node test/safe-test.js
```

This script sends 10 concurrent `withdraw_safe` calls with the nonce lock. All 10 should succeed.

### Step 3: Stress Test

```bash
node test/stress-test.js --concurrency 50 --rounds 5
```

Measures success rate and average confirmation time under load.

### Expected Results

| Variant            | Concurrency | Success Rate | Avg Confirm Time |
|--------------------|-------------|--------------|------------------|
| `withdraw_racey`   | 10          | 30–70%       | 2–5s             |
| `withdraw_safe`    | 10          | 100%         | 3–8s             |
| `withdraw_safe`    | 50          | 100%         | 10–30s           |

---

## Best Practices Checklist

- [ ] **Never assume box selection is safe under concurrency.** Always test with parallel submissions.
- [ ] **Implement a local queue** or mutex around box selection for the same wallet.
- [ ] **Use nonce boxes** (or equivalent) to serialize access at the contract level.
- [ ] **Always invalidate the box cache** before retrying a failed transaction.
- [ ] **Wait for indexer sync** (or use confirmation depth) before selecting boxes.
- [ ] **Run your own indexer** in production to avoid stale data from public endpoints.
- [ ] **Pre-consolidate small boxes** into larger ones to reduce the number of UTXOs.
- [ ] **Implement exponential backoff** with jitter in retry logic.
- [ ] **Monitor box count per wallet** — a high UTXO count increases race probability.
- [ ] **Log every box selection decision** with timestamps for debugging race conditions.

### Anti-Patterns to Avoid

| Anti-Pattern | Why It Fails |
|--------------|--------------|
| Using a global in-memory counter without persistence | Process restart resets the counter |
| Selecting boxes from a stale indexer cache | Boxes already spent in later blocks |
| Retrying with the same inputs | Same boxes, same failure |
| Ignoring change boxes | Wallet becomes "locked" with no spendable boxes |
| Relying on mempool for ordering | Mempool is unordered; two conflicting txs can both be accepted locally |

---

## Further Reading

- [Midnight Documentation — Box Model](https://docs.midnight.network)
- [Cardano UTXO Deep Dive](https://docs.cardano.org/explore-cardano/utxo)
- [EIP-1559 / Account Model Comparison](https://ethereum.org/en/developers/docs/gas/)
- [Heremes Agent Bounties Guide](https://hermes-agent.nousresearch.com/docs/bounties)
- [Compact Language Reference](https://docs.midnight.network/compact)

---

## License

This tutorial and associated code are provided under the MIT License for educational and reference purposes.

---

*Created for Bounty #301 — Concurrent Transactions on Midnight. Questions or improvements? Open an issue or PR.*
