# Phase 3: Decentralized Consensus & On-Chain Finalization Architecture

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

**Current Design (VULNERABLE)**:
```protobuf
message FinalizedBatch {
    uint64 epoch_id = 1;
    bytes merkle_root = 2;  // Root of CID tree
    repeated string cids = 3;  // PROBLEM: Exposes snapshot CIDs
    bytes bls_signature = 4;
    string sequencer_id = 5;
    uint64 timestamp = 6;
    map<string, uint32> cid_votes = 7;  // PROBLEM: Exposes vote details
}
```

**Proposed Secure Design**:
```protobuf
message SecureFinalizedBatch {
    uint64 epoch_id = 1;
    bytes commitment_root = 2;  // Hash of merkle_root + validator_secret
    bytes encrypted_cids = 3;    // Encrypted until reveal phase
    bytes bls_signature = 4;     // Signs the commitment, not raw data
    string sequencer_id = 5;
    uint64 timestamp = 6;
    bytes vote_commitment = 7;   // Hash of actual votes, revealed later
}
```

## 2. P2P Vote Broadcasting Protocol

### Topics Structure
```
/powerloom/finalized-batches/{epoch}  # Epoch-specific voting
/powerloom/finalized-batches/all      # Global monitoring
/powerloom/proposer-election/{epoch}  # Proposer coordination
```

### Voting Window with Commit-Reveal
- **Duration**: 60 seconds per epoch
- **Phases**:
  1. Snapshotter Commit (0-20s): Snapshotters broadcast commitments Hash(CID + nonce)
  2. Snapshotter Reveal (20-30s): Snapshotters broadcast actual CIDs with nonces
  3. Validator Commit (30-40s): Validators see revealed CIDs, determine consensus, broadcast commitments
  4. Validator Reveal (40-45s): Validators reveal actual votes with nonces
  5. Aggregation (45-55s): Collect and verify revealed votes from validators
  6. Submission (55-60s): Proposer submits consensus to chain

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

## Phase 3.5: Commit-Reveal for Snapshot Privacy
- Implement commitment hash generation for snapshots
- Add encrypted submission support in P2P protocol
- Create reveal mechanism after submission deadline
- Update reward logic to only count revealed snapshots
- Test piggybacking prevention under adversarial conditions

# Security Considerations

## Critical Design Issue: Snapshot & Vote Visibility

**Problem**: The current P2P broadcast design has TWO critical visibility issues:

1. **Snapshot Submission Phase**: Snapshots submitted by snapshotter nodes are visible to all network participants before finalization
2. **Validator Voting Phase**: Validators broadcast their votes containing actual CIDs and vote details, allowing other validators to copy votes without performing validation

This defeats the purpose of incentivizing both snapshotters AND validators to perform actual work, as competitors can observe and piggyback on others' computational/validation work without expending resources.

**Impact**:
- Undermines the economic model where rewards are for computation AND validation work
- Creates free-rider problem at both snapshot and validation layers
- Reduces overall network security as fewer nodes perform actual validation
- May lead to race conditions where nodes wait for others to compute/validate first
- Validators can simply copy the majority vote without checking snapshots

**Proposed Solutions**:

### 1. Commit-Reveal Protocol 

#### For Snapshotters (Computation Layer)

**Problem**: Snapshots visible in P2P network allow competitors to piggyback without computation.

**Solution**: Two-phase broadcast - snapshotters submit commitments first, then reveal CIDs after deadline.

```go
// First Broadcast (0-20s): Hide the actual CID
type SnapshotterCommitment struct {
    Epoch       uint64
    ProjectID   string
    Commitment  []byte  // Hash(CID + snapshotter_nonce)
    Timestamp   uint64
    SnapshotterID string
}

// Second Broadcast (20-30s): Reveal the actual CID
type SnapshotterReveal struct {
    Epoch     uint64
    ProjectID string
    CID       string   // The actual IPFS CID
    Nonce     []byte   // Random value proving commitment
    SnapshotterID string
}
```

**Implementation Flow**:
```go
func (s *Snapshotter) HandleSnapshot(epoch uint64, projectID string) {
    // Phase 1: Compute and Commit (0-20s)
    cid := s.computeSnapshot(projectID)
    nonce := generateRandomBytes(32)
    commitment := Hash(cid + nonce)
    
    s.broadcast(SnapshotterCommitment{
        Epoch:       epoch,
        ProjectID:   projectID,
        Commitment:  commitment,
        Timestamp:   time.Now(),
    })
    
    s.storeForReveal(epoch, projectID, cid, nonce)
    
    // Phase 2: Wait then Reveal (at 20s mark)
    s.waitUntil(epoch.RevealTime)
    
    s.broadcast(SnapshotterReveal{
        Epoch:     epoch,
        ProjectID: projectID,
        CID:       cid,
        Nonce:     nonce,
    })
}
```

**Why Two Broadcasts**:
- **First broadcast**: Proves snapshotter computed at specific time without revealing result
- **Second broadcast**: Reveals actual CID, allowing validators to determine consensus
- **Gap between**: Prevents other snapshotters from copying during commit phase

**Verification on Receiving End**:
```go
// Validators must verify snapshotter reveals before accepting them
func (v *Validator) HandleSnapshotterReveal(reveal SnapshotterReveal) error {
    // Step 1: Retrieve the commitment from first broadcast
    commitment := v.getSnapshotterCommitment(
        reveal.Epoch, 
        reveal.ProjectID, 
        reveal.SnapshotterID
    )
    
    if commitment == nil {
        return ErrNoCommitmentFound
    }
    
    // Step 2: Verify reveal matches commitment
    expectedCommitment := Hash(reveal.CID + reveal.Nonce)
    
    if !bytes.Equal(commitment.Commitment, expectedCommitment) {
        // Invalid reveal - snapshotter lied or made error
        v.reportInvalidReveal(reveal.SnapshotterID)
        return ErrInvalidReveal
    }
    
    // Step 3: Check reveal is timely (within reveal window)
    if time.Now() > commitment.Timestamp.Add(REVEAL_DEADLINE) {
        return ErrLateReveal
    }
    
    // Step 4: Accept the CID for consensus calculation
    v.acceptSnapshotCID(reveal.ProjectID, reveal.CID, reveal.SnapshotterID)
    return nil
}

// Similarly for validator-to-validator reveal verification
func (v *Validator) HandleValidatorReveal(reveal ValidatorReveal) error {
    commitment := v.getValidatorCommitment(reveal.Epoch, reveal.ValidatorID)
    
    expectedCommitment := Hash(serialize(reveal.ProjectCIDs) + reveal.Nonce)
    
    if !bytes.Equal(commitment.Commitment, expectedCommitment) {
        v.reportInvalidValidatorReveal(reveal.ValidatorID)
        return ErrInvalidReveal
    }
    
    // Accept the vote for aggregation
    v.acceptValidatorVote(reveal)
    return nil
}
```

#### For Validators (Consensus Layer)

**Problem**: Validators broadcasting votes with visible CIDs allows copying without validation work.

**Solution**: Lightweight commit-reveal using nonces to ensure unique commitments.

```go
// Phase 1: Commit (0-10 seconds)
type ValidatorCommitment struct {
    Epoch       uint64
    Commitment  []byte  // Hash(projectCIDMapping + validatorNonce)
    Timestamp   uint64
    ValidatorID string
}

// Phase 2: Reveal (10-15 seconds)
type ValidatorReveal struct {
    Epoch       uint64
    ProjectCIDs map[string]string  // projectID -> finalized CID
    Nonce       []byte            // Random 32-byte value
    ValidatorID string
}
```

**Implementation**:
```go
func (v *Validator) CommitPhase(epoch uint64) {
    // Step 1: Determine CIDs based on snapshotter consensus
    projectCIDs := v.calculateFinalizedCIDs()
    
    // Step 2: Generate random nonce for this epoch
    nonce := generateRandomBytes(32)
    
    // Step 3: Create commitment
    commitment := Hash(serialize(projectCIDs) + nonce)
    
    // Step 4: Store nonce for reveal
    v.storeNonce(epoch, nonce)
    
    // Step 5: Broadcast commitment immediately
    v.broadcast(commitment)
}

func (v *Validator) RevealPhase(epoch uint64) {
    nonce := v.getNonce(epoch)
    v.broadcast(ValidatorReveal{
        ProjectCIDs: v.finalizedCIDs,
        Nonce: nonce,
    })
}
```

**Why Nonces Are Essential**:
- Without nonce: Validators with same votes → same commitment → can copy
- With nonce: Each commitment unique → cannot determine agreement until reveal
- Copying becomes impossible during commit phase

### 2. Threshold Encryption
- Use threshold cryptography where k-of-n sequencers must cooperate to decrypt
- Snapshots remain encrypted until sufficient sequencers agree to reveal
- Prevents premature exposure of computational results

### 3. Zero-Knowledge Proofs of Computation
- Require snapshotters to provide ZK proof they performed computation
- Proof validates work was done without revealing results
- More complex but provides strongest guarantee

### 4. Economic Disincentives
- Slashing for nodes submitting identical snapshots without proof of work
- Time-based rewards favoring early submitters
- Reputation system tracking computation history

**Slashing Conditions for Validators**:
```solidity
contract ValidatorSlashing {
    function verifyCommitReveal(
        ValidatorCommitment memory commitment,
        ValidatorReveal memory reveal
    ) public {
        // Check commitment matches reveal
        bytes32 expected = keccak256(
            abi.encodePacked(reveal.projectCIDs, reveal.nonce)
        );
        
        if (expected != commitment.commitment) {
            slash(reveal.validatorID, "Invalid reveal");
        }
        
        // Check timely reveal
        if (block.timestamp > commitment.timestamp + REVEAL_DEADLINE) {
            slash(reveal.validatorID, "Late reveal");
        }
        
        // Check for consistent late commits (pattern analysis)
        if (isConsistentlyLate(reveal.validatorID)) {
            slash(reveal.validatorID, "Pattern of copying behavior");
        }
    }
}
```

**Recommendation**: Implement commit-reveal as Phase 3.5, with ZK proofs as future enhancement in Phase 4.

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

### 5. Snapshot Piggybacking
- **Attack**: Competitors observe snapshots in P2P network and reuse computational work without doing computation
- **Mitigation**: 
  - Implement commit-reveal scheme where snapshots are initially submitted encrypted
  - Add proof-of-computation requirements (ZK proofs or computation attestations)
  - Time-lock encryption until after submission deadline
  - Economic incentives that make piggybacking unprofitable vs honest computation

## Critical Gap: DHT Poisoning & Peer Identity Management

**Current State**: The network has no protection against DHT poisoning attacks where malicious actors can disrupt peer discovery and routing.

### The DHT Poisoning Problem

DHT (Distributed Hash Table) poisoning occurs when:
1. **Multiple Peer IDs from Same IP**: Attacker runs many libp2p nodes from one machine
2. **Stale DHT Entries**: Peers advertise on same port with different IDs across restarts
3. **IP Address Spoofing**: False routing information propagates through the network

### Why This Is Critical

**Impact on Network Operations:**
- **Discovery Failures**: New peers cannot find legitimate nodes
- **Routing Corruption**: Messages get routed to wrong/dead peers  
- **Gossipsub Mesh Instability**: Topic meshes form incorrectly
- **Connection Exhaustion**: Nodes waste slots connecting to phantom peers

### Real Attack Scenarios Observed

**Scenario 1: Port Reuse DHT Poisoning**
- Node restarts with new random Peer ID on same port
- DHT contains both old and new entries for same IP:port
- Peers trying to connect get "address in use" or "connection refused"
- Example: Running p2p-debugger and unified sequencer on same VPS caused immediate discovery failures

**Scenario 2: Sybil DHT Attack**
- Attacker creates 1000 Peer IDs from single IP
- All advertise on rendezvous point
- Honest nodes' routing tables fill with attacker's IDs
- Real peers become unreachable (eclipse attack)

**Scenario 3: Peer ID Spoofing**
- Attacker observes legitimate Peer ID
- Creates node claiming same ID but different IP
- DHT returns conflicting addresses for same peer
- Connections fail or go to attacker

### Required Solutions for DHT Poisoning

**Immediate Mitigations:**

1. **Persistent Peer IDs**: 
   - All nodes MUST use consistent private keys (no random generation)
   - Store keys in environment/config, not generate on startup
   - Prevents stale DHT entries from same node

2. **IP-Based Connection Limits**:
   ```go
   // Track peer IDs per IP address
   type IPTracker struct {
       peersByIP map[string][]peer.ID
       maxPerIP  int // e.g., 5
   }
   ```

3. **Port Diversity Enforcement**:
   - Reject multiple peer IDs advertising same IP:port
   - Require different ports for different peer IDs on same IP

**Medium-Term Solutions:**

4. **Signed Peer Records**:
   - Use libp2p signed peer records
   - Cryptographically prove IP address ownership
   - Reject unsigned or invalid records

5. **Reputation-Based DHT**:
   - Weight DHT entries by peer reputation
   - Ignore entries from new/untrusted peers
   - Gradually accept new peers after good behavior

6. **Connection Manager Integration**:
   ```go
   connMgr.SetPeerIPLimit(5)  // Max 5 peers per IP
   connMgr.SetSubnetLimit(20) // Max 20 peers per /24
   ```

### Implementation Priority

**Immediate (Before Opening Network):**
- Add basic rate limiting (100 msgs/peer/second)
- Validate signatures before queuing
- Add metrics for spam detection

**Next Phase (With Early Adopters):**
- Implement reputation scoring
- Add temporary blacklisting
- Test under real network conditions

**Full Production (When Fully Decentralized):**
- Full blacklist manager with persistent storage
- Consensus-based ban decisions
- Economic penalties for violations

### Deployment Strategy

Since mainnet is already running with centralized sequencer:
- Snapshotters can opt-in to P2P network while maintaining local collector fallback
- Parallel operation allows testing without disrupting mainnet
- Gradual migration as confidence grows
- No hard switchover required

### Why This Wasn't Needed Initially

During development with known participants, spam protection wasn't critical. But as the network opens to:
- Unknown participants
- Competitive economic incentives
- Potentially adversarial actors

Peer management becomes THE critical security component.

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
7. **Snapshot Privacy**: Commit-reveal vs ZK proofs vs threshold encryption?
8. **Piggybacking Prevention**: How to ensure nodes perform actual computation?
9. **Reveal Timing**: Fixed deadline vs dynamic based on participation?

# Next Steps

1. Review and approve architecture
2. Set up development environment with 5+ nodes
3. Implement Phase 3.1 (local finalization)
4. Deploy test contracts on testnet
5. Begin integration with Phase 2 components