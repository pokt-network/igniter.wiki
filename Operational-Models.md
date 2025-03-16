# Operational Models Overview

This pages groups the individual operational input and response models involved in the different system operations. Some of these models will link back to the persistence models.

# Operations

## Calculate Stake Distribution

### Request

```typescript
interface Request {
  stakeAmount: number;
}
```

### Response

```typescript
interface Response {
  StakeDistributionOffers: StakeDistributionOffer[];
}
```

### StakeDistributionOffer

```typescript
interface StakeDistributionOffer {
   providerId: string;
   name: string;
   fee: number;
   rewards: number;
   stakeDistribution: NodeStakeDistributionItem[];
}
```

#### StakeDistributionItem

```typescript
interface NodeStakeDistributionItem {
   bin: '15k' | '30k' | '45k' | '60k' | 'Validator';
   qty: number;
}
```