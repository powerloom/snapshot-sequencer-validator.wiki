# Technical Reference - Powerloom Decentralized Sequencer-Validator (DSV) Network

## Table of Contents
1. [Repository Structure](#repository-structure)
2. [Architecture Overview](#architecture-overview)
3. [Docker Configurations](#docker-configurations)
4. [Message Specifications](#message-specifications)
5. [Network Configuration](#network-configuration)
6. [Environment Variables](#environment-variables)
7. [Build and Deployment](#build-and-deployment)
8. [Monitoring and Operations](#monitoring-and-operations)
9. [Performance Characteristics](#performance-characteristics)
10. [Storage Integration](#storage-integration)

## Repository Structure

```
snapshot-sequencer-validator/
├── README.md                           # Project overview and quick start
├── LICENSE                            # Apache 2.0 License
├── go.mod                             # Go 1.25 dependencies
├── go.sum                             # Dependency checksums
├── .env.example                       # Environment configuration template
├── launch.sh                          # Main orchestrator script
├── start.sh                           # Service starter script
├── stop.sh                            # Service stopper script
├── build.sh                           # Build all binaries
├── build-docker.sh                    # Build Docker images
│
├── cmd/                               # Entry points for services
│   ├── unified/                      # Unified binary (all components)
│   │   └── main.go                   # Main entry with component toggles
│   └── sequencer-consensus-test/     # Consensus testing binary
│       └── main.go                   # P2P consensus tester
│
├── pkgs/                              # Core packages
│   ├── p2p/                         # P2P networking layer
│   │   ├── host.go                 # libp2p host management
│   │   └── batch_broadcaster.go    # Batch broadcasting logic
│   │
│   ├── gossipconfig/                # Gossipsub configurations
│   │   ├── snapshot_submissions_mesh.go  # Submission topic config
│   │   └── validator_votes_mesh.go       # Consensus topic config
│   │
│   ├── submissions/                 # Submission handling
│   │   ├── types.go                # Submission data structures
│   │   └── dequeuer.go             # Queue processing logic
│   │
│   ├── consensus/                   # Consensus implementation
│   │   ├── batch_generator.go      # Merkle tree batch generation
│   │   └── signature_aggregator.go # BLS signature aggregation (mocked)
│   │
│   ├── ipfs/                        # IPFS integration
│   │   └── client.go               # Kubo/Boxo client implementation
│   │
│   ├── identity/                    # Identity verification
│   │   └── verifier.go             # Slot ownership verification
│   │
│   ├── deduplication/               # Deduplication service
│   │   └── deduplicator.go         # Redis-based dedup with LRU cache
│   │
│   ├── eventmonitor/                # Event monitoring
│   │   ├── monitor.go              # EpochReleased event watcher
│   │   └── abi_loader.go           # Contract ABI loader
│   │
│   └── workers/                     # Worker management
│       └── monitoring.go            # Pipeline health monitoring
│
├── docker/                            # Docker configurations
│   ├── Dockerfile                   # Unified service image
│   ├── Dockerfile.bootstrap         # Bootstrap node image
│   └── Dockerfile.debug             # Debug tools image
│
├── docker-compose.yml                # Production deployment
├── docker-compose.distributed.yml   # Distributed deployment
├── docker-compose.debug.yml         # Debug configuration
├── docker-compose.snapshot-sequencer.yml # Legacy compatibility
│
├── scripts/                          # Operational scripts
│   ├── monitor_simple.sh           # Basic monitoring
│   ├── monitor_pipeline.sh         # Pipeline status monitor
│   ├── monitor_batch_docker.sh     # Docker batch monitor
│   └── check_batch_status.sh       # Batch verification
│
├── docs/                             # Documentation
│   ├── VPS_DEPLOYMENT.md           # VPS deployment guide
│   ├── P2P_NETWORK_SETUP_GUIDE.md  # P2P network setup
│   ├── GOSSIPSUB_MESH_PARAMETERS_REFERENCE.md # Mesh tuning
│   └── MONITORING_GUIDE.md         # Monitoring setup
│
├── abi/                              # Contract ABIs
│   └── ProtocolContract.json       # Protocol state contract ABI
│
└── bin/                              # Built binaries (gitignored)
    └── unified                      # Main executable
```

## Architecture Overview

### Unified Service Architecture
The DSV network uses a **unified binary architecture** where a single executable runs multiple components based on environment toggles:

- **P2P Listener** (`ENABLE_LISTENER=true`): Receives snapshot submissions via gossipsub
- **Dequeuer** (`ENABLE_DEQUEUER=true`): Processes submissions from Redis queue
- **Finalizer** (`ENABLE_FINALIZER=true`): Generates Merkle batches and stores to IPFS
- **Consensus** (`ENABLE_CONSENSUS=true`): Participates in validator voting
- **Event Monitor** (`ENABLE_EVENT_MONITOR=true`): Watches for EpochReleased events

### Data Flow Pipeline
```
EpochReleased Event → Submission Window Opens
    ↓
P2P Submissions (gossipsub) → Redis Queue
    ↓
Dequeuer Workers → Validation & Processing
    ↓
Finalizer → Merkle Tree Generation → IPFS Storage
    ↓
Consensus Voting (CID exchange) → Finalized Batch
```

## Docker Configurations

### Main Dockerfile (Go 1.25)
```dockerfile
FROM golang:1.25-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o unified cmd/unified/main.go

FROM alpine:latest
RUN apk --no-cache add ca-certificates bash
WORKDIR /root/
COPY --from=builder /app/unified .
COPY --from=builder /app/abi ./abi
ENTRYPOINT ["./unified"]
```

### Docker Compose Services
```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes

  ipfs:
    image: ipfs/kubo:latest
    ports:
      - "5001:5001"  # API
      - "8080:8080"  # Gateway
    volumes:
      - ipfs-data:/data/ipfs
    environment:
      - IPFS_PROFILE=server

  unified-sequencer:
    image: powerloom/sequencer-validator:latest
    depends_on:
      - redis
      - ipfs
    environment:
      - SEQUENCER_ID=unified-1
      - REDIS_HOST=redis
      - IPFS_HOST=ipfs:5001
      - ENABLE_LISTENER=true
      - ENABLE_DEQUEUER=true
      - ENABLE_FINALIZER=true
      - BOOTSTRAP_MULTIADDR=${BOOTSTRAP_MULTIADDR}
    ports:
      - "9001:9001"  # P2P port
      - "8080:8080"  # API port
    volumes:
      - ./config:/root/config
    restart: unless-stopped

volumes:
  redis-data:
  ipfs-data:
```

## Message Specifications

### P2P Submission Format
```go
type P2PSnapshotSubmission struct {
    RequestID    string `json:"request_id"`
    SnapshotCID  string `json:"snapshot_cid"`
    EpochID      uint64 `json:"epoch_id"`
    ProjectID    string `json:"project_id"`
    SlotID       uint64 `json:"slot_id"`
    Timestamp    int64  `json:"timestamp"`
    SubmitterPeerID string `json:"submitter_peer_id"`
    Signature    []byte `json:"signature"`
}
```

### Submission Metadata (Phase 2-3)
```go
type SubmissionMetadata struct {
    SubmitterID   string    // Peer/slot ID
    SnapshotCID   string    // Submitted data CID
    Timestamp     uint64
    Signature     []byte
    SlotID        uint64
    VoteCount     int       // Consensus tracking
}
```

### Finalized Batch Structure
```go
type FinalizedBatch struct {
    EpochID           uint64                              `json:"epochId"`
    BatchCID          string                              `json:"batchCid"`
    MerkleRoot        string                              `json:"merkleRoot"`
    SubmissionDetails map[string][]SubmissionMetadata    `json:"submissionDetails"`
    ProjectVotes      map[string]map[string]int          `json:"projectVotes"`
    BLSSignature      string                              `json:"blsSignature"`
    Timestamp         int64                               `json:"timestamp"`
}
```

## Network Configuration

### P2P Topics
```yaml
# Discovery and bootstrapping
discovery_topic: /powerloom/snapshot-submissions/0

# Main submission topic
submission_topic: /powerloom/snapshot-submissions/all

# Consensus topics (Phase 3)
consensus_topic: /powerloom/consensus/votes
batch_broadcast: /powerloom/consensus/batches

# Rendezvous point
rendezvous: powerloom-snapshot-sequencer-network
```

### Gossipsub Parameters
```yaml
# Mesh configuration (from gossipconfig package)
D: 8            # Target mesh degree
Dlo: 6          # Low watermark
Dhi: 12         # High watermark
Dlazy: 6        # Gossip degree

# Timing
HeartbeatInterval: 700ms
HistoryLength: 5
HistoryGossip: 3

# Network
FloodPublish: true
PeerExchange: true
DirectPeers: []  # Bootstrap nodes
```

## Environment Variables

### Core Configuration
```bash
# Identity
SEQUENCER_ID=unified-sequencer-1
PRIVATE_KEY=                    # Auto-generated if empty
PUBLIC_IP=                       # Public IP for NAT traversal

# P2P Network
P2P_PORT=9001
BOOTSTRAP_MULTIADDR=             # Required for peer discovery
RENDEZVOUS_POINT=powerloom-snapshot-sequencer-network

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_DB=0
REDIS_PASSWORD=
```

### Component Toggles
```bash
ENABLE_LISTENER=true            # P2P gossipsub listener
ENABLE_DEQUEUER=true            # Queue processor
ENABLE_FINALIZER=true           # Batch finalization
ENABLE_CONSENSUS=true           # Validator consensus
ENABLE_EVENT_MONITOR=false      # Epoch event monitoring
```

### Worker Configuration
```bash
# Dequeuer
DEQUEUER_WORKERS=5              # Parallel submission processors
DEQUEUER_REPLICAS=3             # Docker compose scaling
SUBMISSION_FORMAT_STRATEGY=auto # auto, single, batch

# Finalizer
FINALIZER_WORKERS=5             # Parallel batch processors
FINALIZATION_BATCH_SIZE=20      # Projects per batch part
FINALIZER_REPLICAS=2            # For redundancy
```

### Storage & IPFS
```bash
STORAGE_PROVIDER=ipfs           # Currently only IPFS implemented
IPFS_HOST=localhost:5001        # IPFS API endpoint
DA_PROVIDER=none                # Future: eigenda, celestia, avail
```

### Blockchain Configuration
```bash
# Powerloom Protocol Chain
POWERLOOM_RPC_NODES=http://localhost:8545,http://localhost:8546
PROTOCOL_STATE_CONTRACT=0xE88E5f64AEB483d7057645326AdDFA24A3B312DF
DATA_MARKET_ADDRESSES=0x0C2E22fe7526fAeF28E7A58c84f8723dEFcE200c

# Source Chain
SOURCE_RPC_NODES=["https://eth-mainnet.g.alchemy.com/v2/KEY"]
CONTRACT_ABI_PATH=./abi/ProtocolContract.json
```

### Event Monitoring
```bash
SUBMISSION_WINDOW_DURATION=60    # Seconds
MAX_CONCURRENT_WINDOWS=100
EVENT_POLL_INTERVAL=12
EVENT_START_BLOCK=0             # 0 = current block
EVENT_BLOCK_BATCH_SIZE=1000
```

### Performance & Debugging
```bash
# Connection Manager
CONN_MANAGER_LOW_WATER=100
CONN_MANAGER_HIGH_WATER=400
GOSSIPSUB_HEARTBEAT_MS=700

# Deduplication
DEDUP_ENABLED=true
DEDUP_LOCAL_CACHE_SIZE=10000
DEDUP_TTL_SECONDS=7200

# Monitoring
DEBUG_MODE=false
LOG_LEVEL=info
METRICS_PORT=9090
API_PORT=8080
PIPELINE_HEALTH_MONITORING=false
```

## Build and Deployment

### Building from Source
```bash
# Clone repository
git clone https://github.com/powerloom/snapshot-sequencer-validator
cd snapshot-sequencer-validator/decentralized-sequencer

# Build unified binary
./build.sh
# Output: bin/unified

# Build Docker images
./build-docker.sh
```

### Deployment Methods

#### 1. Launch Script (Recommended)
```bash
# Configure .env file
cp .env.example .env
nano .env

# Use launch script for management
./launch.sh build    # Build binaries
./launch.sh start    # Start services
./launch.sh stop     # Stop services
./launch.sh restart  # Restart services
./launch.sh logs     # View logs
./launch.sh status   # Check status
./launch.sh monitor  # Run monitor script
```

#### 2. Docker Compose
```bash
# Start all services
docker compose -f docker-compose.yml up -d

# Scale dequeuer workers
docker compose up -d --scale unified-sequencer=3

# View logs
docker compose logs -f unified-sequencer
```

#### 3. Direct Binary
```bash
# Export environment variables
export SEQUENCER_ID=node-1
export REDIS_HOST=localhost
export ENABLE_LISTENER=true
export ENABLE_DEQUEUER=true

# Run unified binary
./bin/unified
```

## Monitoring and Operations

### Monitor Scripts
```bash
# Basic monitoring
./scripts/monitor_simple.sh

# Pipeline monitoring (comprehensive)
./scripts/monitor_pipeline.sh

# Docker-specific monitoring
./scripts/monitor_batch_docker.sh

# Batch status check
./scripts/check_batch_status.sh <epoch_id>
```

### Key Redis Structures
```yaml
# Submission queues
submissionQueue: Raw P2P submissions
processingSubmission:{id}: Submission being processed
{protocol}:{market}:processed:{seq}:{id}: Validated submissions
{protocol}:{market}:epoch:{id}:processed: Epoch submissions

# Windows
epoch:{market}:{epochId}:window: Status (open/closed with 1hr TTL)

# Finalization
{protocol}:{market}:finalizationQueue: Ready for finalization
batch:finalized:{epochId}: Finalized batches with IPFS CID

# Monitoring
pipeline:health:{component}: Component health status
submission_stats:{epochId}: Epoch statistics
```

### API Endpoints
```yaml
# Health Check
GET /health
Response: {"status": "healthy", "version": "1.0.0", "uptime": 3600}

# P2P Status
GET /p2p/status
Response: {
  "peer_id": "12D3KooW...",
  "connected_peers": 42,
  "subscribed_topics": ["/powerloom/snapshot-submissions/all"],
  "mesh_peers": {"topic": 5}
}

# Queue Status
GET /queue/status
Response: {
  "submission_queue_depth": 234,
  "processing_rate": 523.4,
  "active_workers": 5,
  "processed_total": 12345
}

# Batch Status
GET /batch/{epochId}
Response: {
  "epoch_id": 1234,
  "batch_cid": "QmXxx...",
  "merkle_root": "0xabc...",
  "submission_count": 45
}
```

## Performance Characteristics

### Current Metrics (Phase 2-3)
| Component | Performance | Notes |
|-----------|------------|-------|
| P2P Message Propagation | <1s (subsecond) | Mesh network with flood publishing |
| Submission Processing | 500-1000/s | With 5 workers × 3 replicas |
| Batch Finalization | <5s per epoch | Parallel merkle generation |
| IPFS Upload | 99%+ success | With retry mechanism |
| Consensus Formation | Near-instant | CID-based voting (90% bandwidth reduction) |

### Scalability
- **Horizontal Scaling**: Add more unified instances with same config
- **Worker Scaling**: Increase DEQUEUER_WORKERS and FINALIZER_WORKERS
- **Redis Clustering**: Supports Redis cluster mode for queue distribution
- **IPFS Pinning**: Multiple IPFS nodes for redundancy

## Storage Integration

### IPFS (Current Implementation)
```go
// Using Kubo/Boxo client
type IPFSClient struct {
    client *rpc.HttpApi
    ctx    context.Context
}

// Graceful degradation when IPFS unavailable
if ipfsClient == nil {
    log.Warn("IPFS not available, skipping storage")
    return
}
```

### Future Storage Providers (Phase 4)
- **EigenDA**: For Ethereum-aligned data availability
- **Celestia**: For sovereign rollup deployments
- **Arweave**: For permanent archival storage

---

*This technical reference reflects the current Phase 2-3 implementation of the DSV network. For latest updates, see the [repository](https://github.com/powerloom/snapshot-sequencer-validator).*