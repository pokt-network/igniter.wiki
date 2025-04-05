# Persistence Model

This model describes how user interactions (activities) are executed and tracked through transactions, as well as how nodes are staked or unstaked within a decentralized network environment.

Entities


# Entities

### Activity

#### Description

Represents a user interaction. On the abstract, an activity defines what operation the user is trying to perform, in what status is this operation or its outcome if it is completed and the list of transactions involved.

The different supported activities are:

Stake: Create new node instances on the network
Unstake: Remove a node instance from the network
SendOperationalFunds: Transfer funds to a given node

```typescript
interface Activity {
  id: string; // UUID representing the unique identifier for the activity
  type: "Stake" | "Unstake" | "SendOperationalFunds"; // Type of activity
  transactions: Transaction[]; // Array of related transactions
  status: "Pending" | "Success" | "Failure"
  seenOn?: number; // timestamp of when  the activity was first seen by the user
}
```

### Transaction

#### Description

Represents a single blockchain-level operation, including details about its status, timestamps, dependencies, and payload.

```typescript
interface Transaction {
  id: string; // UUID representing the unique identifier for the transaction
  hash: string; // Unique transaction hash
  type: "Stake" | "Unstake" | "OperationalFunds"; // Type of transaction
  status: "Pending" | "Success" | "Failure" | "Not Executed"; // Transaction status
  executionHeight: number; // Block height at which execution occurred
  executionTimestamp: number; // Timestamp of execution (Unix time in milliseconds)
  verificationHeight: number; // Block height at which verification occurred
  fromAddress: string;
  verificationTimestamp: number; // Timestamp of verification (Unix time in milliseconds)
  dependsOn: string; // UUID of the transaction this one depends on
  signedPayload: string; // Signed payload of the transaction
  signatureTimestamp: number; // Timestamp of signature (Unix time in milliseconds)
  activityID: string; // UUID of the related Activity
}

```

### Node

#### Description

Represents a node within the network. Tracks its address, staking status, the amount staked, and the bin classification for operational categorization.

```typescript
interface Node {
  address: string; // Unique address identifier for the node
  status: "Staked" | "Unstaking" | "Unstaked"; // Current status of the node
  stakeAmount: number; // Amount staked by the node
  bin: "15k" | "30k" | "45k" | "60k" | "Validator"; // Bin classification of the node
}
```

### Provider

```typescript
export interface Provider {
  id: number;
  name: string;
  publicKey: string;
  url: string;
  enabled: boolean;
  visible: boolean;
  fee: string;
  domains: string[];
  minimumStake: number;
  operationalFunds: number;
  createdAt: Date | null;
  updatedAt: Date | null;
}

```

#### Description

Stores all relevant information associated to a given service provider.