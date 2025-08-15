# What We're Building

Building on the P2P network from Phase 1, Phase 2 implements the core sequencer functionality: high-throughput message processing, consensus calculation, and data finalization. The critical bottleneck we're solving is the single-threaded dequeuer that limits throughput to 10-50 messages/second.

# Current Status

- 🚧 **Dequeuer Optimization** - Implementing worker pool pattern
- 📝 **Consensus Design** - Defining voting mechanism
- 🔄 **Integration** - Connecting all sequencer components

# Critical Problem: Dequeuer Bottleneck

## The Issue
```go
// CURRENT: Single-threaded blocking
func startSubmissionDequeuer() {
    for {
        result, _ := redis.BRPop(ctx, 0, "submissionQueue")
        // Process one at a time = 10-50 msg/s
    }
}
```

## The Solution: Worker Pool Pattern
```go
// TARGET: Concurrent processing
type DequeuerPool struct {
    workers     int        // 10 workers
    concurrency int        // 5 concurrent ops per worker
    redis       *redis.Client
    processor   SubmissionProcessor
}

// Result: 10 workers × 5 ops × 3 replicas = 500-1500 msg/s
```

# Components to Build

## 1. Enhanced Dequeuer
**Status**: 🚧 In Development

**What it does**: Processes submission queue with concurrent workers

**Key Tasks**:
- [ ] Implement worker pool pattern
- [ ] Add semaphore-based concurrency control
- [ ] Create batch processing capabilities
- [ ] Implement retry mechanism with exponential backoff
- [ ] Add metrics collection (Prometheus)

**Help Wanted**:
- Go developers familiar with concurrency patterns
- Experience with Redis optimization
- Performance testing expertise

## 2. Consensus Engine
**Status**: 📝 Design Phase

**What it does**: Achieves agreement on snapshot batches across validators

**Key Tasks**:
- [ ] Define submission window closure trigger
- [ ] Implement CID selection from submission pool
- [ ] Create Merkle tree generation for batch roots
- [ ] Design P2P voting mechanism via Gossipsub
- [ ] Implement vote tallying and quorum detection (2/3 majority)

**Help Wanted**:
- Consensus algorithm experience
- Cryptography knowledge (Merkle trees, signatures)
- P2P protocol design

## 3. Finalizer Integration
**Status**: 📝 Design Phase

**What it does**: Finalizes consensus results and prepares for storage/chain submission

**Key Tasks**:
- [ ] Connect to consensus engine output
- [ ] Implement IPFS upload for snapshot data
- [ ] Create batch metadata structure
- [ ] Prepare for on-chain submission (Phase 3)
- [ ] Add fallback mechanisms for failed uploads

**Help Wanted**:
- IPFS integration experience
- Smart contract interaction (go-ethereum)
- Data structure optimization

## 4. Component Unification
**Status**: 🔄 Planning

**What it does**: Combines all components into a single deployable service

**Key Tasks**:
- [ ] Create unified repository structure
- [ ] Implement component toggle system (env-based)
- [ ] Design inter-component communication (channels vs queues)
- [ ] Create Docker multi-stage build
- [ ] Write docker-compose orchestration

**Structure**:
```
decentralized-sequencer/
├── cmd/
│   ├── unified/      # All components
│   ├── listener/     # P2P listener (from Phase 1)
│   ├── dequeuer/     # Worker pool processor
│   └── finalizer/    # Consensus finalizer
├── pkg/
│   ├── consensus/    # Voting logic
│   ├── dequeuer/     # Worker pool implementation
│   └── storage/      # IPFS integration
```

# Performance Targets

| Component | Current | Target | Method |
|-----------|---------|--------|--------|
| Message Throughput | 10-50/s | 500-1500/s | Worker pools |
| Consensus Time | N/A | <5s per epoch | Parallel voting |
| IPFS Upload | N/A | 99.9% success | Retry logic |
| Queue Depth | Unbounded | <1000 | Backpressure |

# How to Contribute

## Getting Started
1. **Read Phase 1 docs** - Understand the P2P foundation
2. **Join Discussions** - Check open topics in GitHub Discussions
3. **Pick a component** - Choose based on your expertise
4. **Claim a task** - Comment on the issue/discussion
5. **Submit PR** - Include tests and benchmarks

## Development Setup
```bash
# Clone repository
git clone https://github.com/powerloom/decentralized-sequencer
cd decentralized-sequencer

# Run existing Phase 1 P2P network
docker-compose up -d bootstrap listener

# Run Redis for queue
docker run -d -p 6379:6379 redis:alpine

# Start development
go run cmd/dequeuer/main.go
```

## Testing Requirements
- Unit tests for all new functions
- Integration tests for component interaction
- Benchmark tests for performance-critical paths
- Load tests proving throughput targets

# Current Discussions

## Open Topics
- **Consensus Algorithm Choice** - BFT vs simple majority
- **Batch Size Optimization** - Fixed vs dynamic sizing
- **Queue Architecture** - Redis vs embedded options
- **Message Format** - Protobuf vs JSON

## Design Decisions Needed
- Epoch duration and submission windows
- Quorum requirements (2/3 vs 3/4)
- Slashing conditions for Phase 4
- Storage redundancy requirements

# Integration Points

## From Phase 1
- P2P message reception via Gossipsub
- Redis queue populated by listener
- Bootstrap network infrastructure

## To Phase 3
- Finalized batches ready for chain submission
- IPFS CIDs for data availability
- Consensus proofs for validation

# Success Criteria

## Must Have
- [ ] 10x throughput improvement (500+ msg/s)
- [ ] Consensus reaching finality within 5 seconds
- [ ] Zero message loss under normal conditions
- [ ] Horizontal scaling capability

## Nice to Have
- [ ] Dynamic worker pool sizing
- [ ] Automatic failover for component failures
- [ ] Real-time metrics dashboard
- [ ] Automated performance regression tests

# Resources

## Documentation
- [Phase 1 Complete](./Phase-1:-P2P-Network-Foundation) - P2P foundation
- [Architecture Overview](./MASTER_PLAN.md) - System design
- [Technical Reference](./TECHNICAL_REFERENCE.md) - Implementation details

## Code Examples
- [Worker Pool Pattern](../examples/worker-pool)
- [Consensus Voting](../examples/consensus)
- [IPFS Integration](../examples/ipfs)

## External References
- [Redis Concurrency Patterns](https://redis.io/docs/manual/patterns/)
- [Go Concurrency](https://go.dev/blog/pipelines)
- [IPFS Go Client](https://github.com/ipfs/go-ipfs-api)
- [Gossipsub Spec](https://github.com/libp2p/specs/blob/master/pubsub/gossipsub)

# Help Wanted

## Skills Needed
- Go developers familiar with concurrency patterns
- Experience with consensus algorithms
- IPFS integration knowledge
- Performance testing expertise

*Note: This is an open-source project. Contributors participate voluntarily.*

# Questions?

Join the discussion:
- GitHub Discussions

---

*This is a living document. As components are completed, this page will be updated with progress and new tasks.*