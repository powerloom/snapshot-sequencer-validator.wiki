# Overview

Phase 3 transforms the unified sequencer nodes from Phase 2 into a fully decentralized consensus network where:
- Each sequencer independently calculates and broadcasts finalized batches as "votes"
- A pseudorandomly selected proposer aggregates votes and submits to chain
- The system maintains Byzantine fault tolerance through stake-based participation

# Architecture Overview

```mermaid
graph TB
    subgraph "Epoch N"
        S1[Sequencer 1] -->|Finalized Batch| P2P[P2P Gossipsub Network]
        S2[Sequencer 2] -->|Finalized Batch| P2P
        S3[Sequencer 3] -->|Finalized Batch| P2P
        Sn[Sequencer N] -->|Finalized Batch| P2P
    end
    
    P2P --> AGG[Vote Aggregation]
    AGG --> PROP[Proposer Selection]
    PROP --> CHAIN[On-Chain Submission]
    
    subgraph "Smart Contract Layer"
        CHAIN --> VRF[VRF Oracle]
        CHAIN --> REG[Registry Contract]
        CHAIN --> STATE[Protocol State]
    end
```

# Core Components

## 1. Distributed Batch Finalization

Each sequencer node independently:
1. Processes submissions from P2P network
2. Calculates local consensus on snapshot CIDs
3. Generates batch Merkle root
4. Signs the batch with BLS signature
5. Broadcasts finalized batch as a "vote"

### Message Structure
```protobuf
message FinalizedBatch {
    uint64 epoch_id = 1;
    bytes merkle_root = 2;  // Root of CID tree
    repeated string cids = 3;
    bytes bls_signature = 4;
    string sequencer_id = 5;
    uint64 timestamp = 6;
    map<string, uint32> cid_votes = 7;  // CID -> vote count
}
```

## 2. P2P Vote Broadcasting Protocol

### Topics Structure
```
/powerloom/finalized-batches/{epoch}  # Epoch-specific voting
/powerloom/finalized-batches/all      # Global monitoring
/powerloom/proposer-election/{epoch}  # Proposer coordination
```

### Voting Window
- **Duration**: 30-60 seconds per epoch
- **Phases**:
  1. Collection (0-40s): Gather submissions
  2. Finalization (40-50s): Calculate and broadcast votes
  3. Aggregation (50-55s): Collect peer votes
  4. Submission (55-60s): Proposer submits to chain

## 3. Vote Aggregation Mechanism

### Aggregation Logic
```go
type VoteAggregator struct {
    epoch       uint64
    votes       map[string]*FinalizedBatch  // sequencer_id -> batch
    threshold   float64                      // e.g., 0.66 for 2/3 majority
}

func (va *VoteAggregator) AggregateVotes() (*ConsensusResult, error) {
    // Count votes per unique merkle_root
    rootVotes := make(map[string]int)
    for _, batch := range va.votes {
        rootVotes[hex.EncodeToString(batch.MerkleRoot)]++
    }
    
    // Find majority root
    totalVotes := len(va.votes)
    for root, count := range rootVotes {
        if float64(count)/float64(totalVotes) >= va.threshold {
            return &ConsensusResult{
                MerkleRoot: root,
                VoteCount:  count,
                Signatures: va.collectSignatures(root),
            }, nil
        }
    }
    
    return nil, ErrNoConsensus
}
```

## 4. Proposer Selection Mechanism

### On-Chain VRF-Based Selection
```solidity
contract ProposerSelector {
    mapping(uint256 => address) public epochProposers;
    mapping(address => uint256) public sequencerStakes;
    
    function selectProposer(uint256 epochId) external {
        bytes32 randomSeed = getVRFRandomness(epochId);
        address[] memory activeSequencers = getActiveSequencers();
        
        // Weighted selection based on stake
        uint256 totalStake = getTotalStake();
        uint256 target = uint256(randomSeed) % totalStake;
        
        uint256 cumulative = 0;
        for (uint i = 0; i < activeSequencers.length; i++) {
            cumulative += sequencerStakes[activeSequencers[i]];
            if (cumulative > target) {
                epochProposers[epochId] = activeSequencers[i];
                emit ProposerSelected(epochId, activeSequencers[i]);
                return;
            }
        }
    }
}
```

### Fallback Mechanism
If selected proposer fails:
1. Secondary proposer (deterministic based on epoch)
2. Any sequencer can submit after timeout (60s)
3. First valid submission accepted

## 5. Aggregate Signature & Submission

### BLS Signature Aggregation
```go
type SignatureAggregator struct {
    publicKeys []bls.PublicKey
    signatures []bls.Signature
}

func (sa *SignatureAggregator) Aggregate() (*bls.AggregateSignature, error) {
    // Verify individual signatures
    for i, sig := range sa.signatures {
        if !bls.Verify(sa.publicKeys[i], message, sig) {
            return nil, ErrInvalidSignature
        }
    }
    
    // Create aggregate
    return bls.AggregateSignatures(sa.signatures), nil
}
```

### On-Chain Submission
```go
type ChainSubmitter struct {
    client     *ethclient.Client
    contract   *ProtocolState
    privateKey *ecdsa.PrivateKey
}

func (cs *ChainSubmitter) SubmitBatch(result *ConsensusResult) error {
    // Prepare transaction data
    tx := cs.contract.SubmitFinalizedBatch(
        result.Epoch,
        result.MerkleRoot,
        result.AggregateSignature,
        result.ParticipantBitmap,  // Which sequencers participated
        result.DataHash,          // IPFS or future DA layer
    )
    
    // Sign and send
    signedTx, _ := cs.signTransaction(tx)
    return cs.client.SendTransaction(signedTx)
}
```

# Implementation Phases

## Phase 3.1: Local Finalization & Broadcasting
- Implement local batch finalization in each sequencer
- Add BLS signature generation
- Create P2P broadcast mechanism for votes
- Test multi-node vote propagation

## Phase 3.2: Vote Aggregation & Consensus
- Implement vote collection and storage
- Create aggregation algorithm
- Add signature aggregation
- Test consensus achievement under various conditions

## Phase 3.3: Proposer Selection
- Deploy proposer selection contract
- Integrate VRF oracle (Chainlink/custom)
- Implement proposer determination logic
- Add fallback mechanisms

## Phase 3.4: On-Chain Integration
- Create submission transaction builder
- Implement EigenDA integration
- Add on-chain verification
- Deploy and test contracts

# Security Considerations

## Byzantine Fault Tolerance
- **Assumption**: Up to 1/3 malicious nodes
- **Requirement**: 2/3 honest majority for consensus
- **Protection**: BLS signatures prevent forgery

## Attack Vectors & Mitigations

### 1. Proposer Censorship
- **Attack**: Proposer refuses to submit
- **Mitigation**: Fallback proposers, timeout mechanism

### 2. Vote Manipulation
- **Attack**: Fake votes from non-sequencers
- **Mitigation**: Sequencer registry, signature verification

### 3. Eclipse Attacks
- **Attack**: Isolate honest nodes
- **Mitigation**: Multiple bootstrap nodes, peer diversity

### 4. Stake Grinding
- **Attack**: Manipulate VRF input
- **Mitigation**: Use future block hash, commit-reveal

# Performance Targets

## Throughput
- **Vote Broadcasting**: 100-500 votes/second
- **Aggregation**: < 1 second for 100 sequencers
- **On-chain**: 1 submission per epoch (60s)

## Latency
- **Vote Propagation**: < 500ms across network
- **Consensus Achievement**: < 10s after voting closes
- **Chain Confirmation**: 1-2 blocks (12-24s)

## Scalability
- **Sequencer Count**: 10-100 initially, 1000+ target
- **Network Overhead**: O(n) for broadcasting
- **Storage**: ~10KB per epoch on-chain

# Integration Requirements

## With Phase 2 Components
```go
// Unified sequencer extension
type DecentralizedSequencer struct {
    *UnifiedSequencer  // From Phase 2
    voteAggregator    *VoteAggregator
    proposerSelector  *ProposerSelector
    chainSubmitter    *ChainSubmitter
}
```

## With Staking System
- Sequencer registration with minimum stake
- Stake management for voting weight
- Slashing conditions for misbehavior
- Reward distribution based on participation

## With IPFS (Current)
- Batch data persistence
- CID verification
- Snapshot data storage
- Retrieval mechanisms

## With Data Availability Layers (Future - Phase 4)
- Optional EigenDA integration
- Alternative DA solutions
- Data availability proofs
- Cost optimization

# Testing Strategy

## Unit Tests
- Vote aggregation logic
- Signature verification
- Proposer selection algorithm
- Message serialization

## Integration Tests
- Multi-node voting simulation
- Consensus under partition
- Proposer failover
- End-to-end submission flow

## Stress Tests
- 100+ node network
- High throughput scenarios
- Network partition recovery
- Byzantine behavior simulation

# Monitoring & Observability

## Key Metrics
```yaml
metrics:
  - votes_received_total
  - consensus_achieved_ratio
  - proposer_selection_time
  - submission_success_rate
  - signature_verification_time
  - network_partition_detected
```

## Dashboards
- Voting participation rate
- Consensus achievement timeline
- Proposer performance
- Network health visualization

# Migration Path

## From Centralized (Current)
1. Deploy Phase 2 unified sequencers
2. Run voting in shadow mode (no chain submission)
3. Verify consensus matches centralized results
4. Enable proposer selection
5. Switch to decentralized submission

## Rollback Plan
- Centralized fallback flag in contract
- Admin override for emergency
- Gradual rollout with subset of epochs

# Open Questions & Decisions Needed

1. **VRF Oracle Choice**: Chainlink vs custom implementation?
2. **Epoch Duration**: 60s vs 120s vs variable?
3. **Sequencer Requirements**: Minimum stake amount?
4. **Slashing Conditions**: What behaviors trigger slashing?
5. **Reward Distribution**: Per-epoch vs accumulated?
6. **Data Availability**: EigenDA vs IPFS vs both?

# Next Steps

1. Review and approve architecture
2. Set up development environment with 5+ nodes
3. Implement Phase 3.1 (local finalization)
4. Deploy test contracts on testnet
5. Begin integration with Phase 2 components