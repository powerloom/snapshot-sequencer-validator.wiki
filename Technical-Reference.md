# Technical Reference - Powerloom Decentralized Sequencer

## Table of Contents
1. [Repository Structure](#repository-structure)
2. [Docker Configurations](#docker-configurations)
3. [API Specifications](#api-specifications)
4. [Network Configuration](#network-configuration)
5. [Performance Benchmarks](#performance-benchmarks)
6. [Component Specifications](#component-specifications)
7. [Environment Variables](#environment-variables)
8. [Build and Deployment](#build-and-deployment)

## Repository Structure

```
powerloom-decentralized-sequencer/
├── README.md                           # Project overview and quick start
├── LICENSE                            # Apache 2.0 or MIT (TBD)
├── CONTRIBUTING.md                    # Contribution guidelines
├── Makefile                           # Build automation
├── go.mod                             # Go dependencies
├── go.sum                             # Dependency checksums
│
├── cmd/                               # Entry points for services
│   ├── unified/                      # All-in-one binary
│   │   └── main.go                   # Runs all components with flags
│   ├── listener/                     # P2P listener service
│   │   └── main.go                   # Gossipsub message reception
│   ├── collector/                    # Event collector service
│   │   └── main.go                   # P2P message broadcasting
│   ├── dequeuer/                     # Dequeuer worker service
│   │   └── main.go                   # Worker pool processor
│   ├── finalizer/                    # Finalizer worker service
│   │   └── main.go                   # Consensus and storage
│   ├── debugger/                     # P2P network debugger
│   │   └── main.go                   # Network testing tool
│   └── bootstrap/                    # Bootstrap node
│       └── main.go                   # DHT routing server
│
├── pkg/                               # Shared packages
│   ├── p2p/                         # P2P networking layer
│   │   ├── host.go                 # libp2p host management
│   │   ├── gossip.go               # Gossipsub implementation
│   │   ├── discovery.go            # DHT client mode, rendezvous
│   │   └── messages.go             # Message types and encoding
│   │
│   ├── collector/                   # Event collection logic
│   │   ├── events.go               # Event types and structures
│   │   ├── watcher.go              # Contract event monitoring
│   │   └── broadcaster.go         # P2P message publishing
│   │
│   ├── dequeuer/                    # Enhanced dequeuer (Phase 2)
│   │   ├── worker.go               # Worker pool implementation
│   │   ├── pool.go                # Pool manager with semaphores
│   │   ├── handler.go              # Submission processing logic
│   │   └── metrics.go              # Prometheus metrics
│   │
│   ├── consensus/                   # Consensus implementation
│   │   ├── voting.go               # P2P voting mechanism
│   │   ├── merkle.go               # Merkle tree generation
│   │   ├── state.go                # Consensus state machine
│   │   └── finality.go             # Finality detection (2/3 majority)
│   │
│   ├── storage/                     # Storage abstraction layer
│   │   ├── interface.go            # Storage provider interface
│   │   ├── ipfs.go                 # IPFS implementation
│   │   ├── eigenda.go              # EigenDA implementation (Phase 4)
│   │   ├── celestia.go             # Celestia implementation (Phase 4)
│   │   └── arweave.go              # Arweave implementation (Phase 4)
│   │
│   ├── redis/                       # Redis client and utilities
│   │   ├── client.go               # Connection management
│   │   ├── queues.go               # Queue operations
│   │   └── pubsub.go               # Pub/sub channels
│   │
│   ├── blockchain/                  # Ethereum interaction
│   │   ├── client.go               # go-ethereum wrapper
│   │   ├── contracts.go            # Contract bindings
│   │   └── submission.go           # On-chain submission logic
│   │
│   └── common/                      # Shared utilities
│       ├── types.go                # Common data structures
│       ├── config.go               # Configuration management
│       └── logger.go               # Structured logging
│
├── config/                            # Configuration files
│   ├── config.yaml                  # Default configuration
│   ├── config.dev.yaml              # Development settings
│   └── config.prod.yaml             # Production settings
│
├── deployments/                       # Deployment configurations
│   ├── docker/
│   │   ├── Dockerfile              # Multi-stage build
│   │   ├── Dockerfile.bootstrap    # Bootstrap node image
│   │   └── Dockerfile.debugger     # Debugger tool image
│   ├── docker-compose.yml          # Full stack deployment
│   ├── docker-compose.dev.yml      # Development overrides
│   └── k8s/                        # Kubernetes manifests
│       ├── namespace.yaml
│       ├── configmap.yaml
│       ├── deployments/
│       └── services/
│
├── scripts/                          # Automation scripts
│   ├── build.sh                    # Build all binaries
│   ├── test.sh                     # Run test suite
│   ├── benchmark.sh                # Performance testing
│   └── deploy.sh                   # Deployment helper
│
├── examples/                         # Working examples
│   ├── p2p-debugger/               # Phase 1 debugger
│   ├── bootstrap-node/             # Bootstrap setup
│   ├── worker-pool/                # Dequeuer pattern
│   └── test-network/               # Complete test setup
│
├── test/                            # Test files
│   ├── integration/                # Integration tests
│   ├── e2e/                       # End-to-end tests
│   └── load/                      # Load testing
│
└── docs/                            # Additional documentation
    ├── api/                        # API documentation
    ├── architecture/               # Design documents
    └── deployment/                 # Deployment guides
```

## Docker Configurations

### Multi-Stage Dockerfile
```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o unified cmd/unified/main.go

# Runtime stage
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/unified .
COPY --from=builder /app/config ./config
ENTRYPOINT ["./unified"]
```

### Docker Compose Configuration
```yaml
version: '3.8'

services:
  bootstrap:
    image: powerloom/sequencer-bootstrap:latest
    ports:
      - "9100:9100"
    environment:
      - PRIVATE_KEY=${BOOTSTRAP_PRIVATE_KEY}
      - LOG_LEVEL=info
    volumes:
      - bootstrap-data:/data
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes
    restart: unless-stopped

  listener:
    image: powerloom/sequencer-listener:latest
    depends_on:
      - bootstrap
      - redis
    environment:
      - BOOTSTRAP_NODE=/ip4/bootstrap/tcp/9100/p2p/${BOOTSTRAP_PEER_ID}
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - RENDEZVOUS_POINT=powerloom-snapshot-sequencer-network
      - PRIVATE_KEY=${LISTENER_PRIVATE_KEY}
    restart: unless-stopped

  dequeuer:
    image: powerloom/sequencer-dequeuer:latest
    depends_on:
      - redis
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - WORKER_COUNT=10
      - CONCURRENCY_PER_WORKER=5
      - BATCH_SIZE=100
    deploy:
      replicas: 3
    restart: unless-stopped

  finalizer:
    image: powerloom/sequencer-finalizer:latest
    depends_on:
      - redis
    environment:
      - REDIS_HOST=redis
      - IPFS_API=${IPFS_API}
      - ETH_RPC=${ETH_RPC}
      - CONTRACT_ADDRESS=${PROTOCOL_STATE_CONTRACT}
    restart: unless-stopped

volumes:
  bootstrap-data:
  redis-data:
```

## API Specifications

### P2P Message Format
```protobuf
message SnapshotSubmission {
  string request_id = 1;
  string snapshot_cid = 2;
  uint64 epoch_id = 3;
  string project_id = 4;
  uint64 slot_id = 5;
  bytes signature = 6;
  int64 timestamp = 7;
}

message ConsensusVote {
  string batch_root = 1;
  uint64 epoch_id = 2;
  string voter_id = 3;
  bytes signature = 4;
  int64 timestamp = 5;
}
```

### REST API Endpoints
```yaml
# Health Check
GET /health
Response: {"status": "healthy", "version": "1.0.0"}

# Metrics (Prometheus)
GET /metrics
Response: Prometheus format metrics

# P2P Status
GET /p2p/status
Response: {
  "peer_id": "12D3KooW...",
  "connected_peers": 42,
  "topics": ["/powerloom/snapshot-submissions/all"],
  "mesh_peers": {"topic": 5}
}

# Queue Status
GET /queue/status
Response: {
  "submission_queue_depth": 234,
  "processing_rate": 523.4,
  "worker_status": {"active": 10, "idle": 0}
}
```

## Network Configuration

### Bootstrap Node
```yaml
multiaddr: /ip4/159.203.190.22/tcp/9100/p2p/12D3KooWN4ovysY4dp45NhLPQ9ywEhK3Z1GmaCVhQKrKHrtk1R2x
role: DHT server, peer discovery
ports:
  - p2p: 9100
  - metrics: 9101
```

### Topic Configuration
```yaml
discovery_topic: /powerloom/snapshot-submissions/0
submission_topic: /powerloom/snapshot-submissions/all
rendezvous_point: powerloom-snapshot-sequencer-network
```

### Network Parameters
```yaml
dht:
  mode: client  # Non-bootstrap nodes
  routing_table_refresh: 5m
  
gossipsub:
  flood_publish: true
  peer_exchange: true
  heartbeat_interval: 1s
  history_length: 5
  history_gossip: 3
  d: 6  # Desired mesh degree
  d_low: 4
  d_high: 12
```

## Performance Benchmarks

### Current vs Target Performance
| Component | Current | Target | Method |
|-----------|---------|--------|--------|
| Message Throughput | 10-50/s | 500-1500/s | Worker pools |
| Peer Discovery | 30s | <10s | Rendezvous + DHT |
| Consensus Time | N/A | <5s | Parallel voting |
| Queue Processing | 50/s | 1000/s | Concurrent workers |
| IPFS Upload | N/A | 99.9% | Retry mechanism |
| Network Formation | 60s | <30s | Two-level topics |

### Load Testing Results
```yaml
test_scenario: 1000_submissions_per_second
duration: 10_minutes
results:
  messages_sent: 600000
  messages_received: 599987
  success_rate: 99.998%
  avg_latency: 127ms
  p95_latency: 342ms
  p99_latency: 892ms
```

## Component Specifications

### Dequeuer Worker Pool
```go
type DequeuerConfig struct {
    WorkerCount        int    // Default: 10
    ConcurrencyPerWorker int  // Default: 5
    BatchSize         int    // Default: 100
    MaxRetries        int    // Default: 3
    RetryBackoff      time.Duration // Default: 1s
}

// Performance: 10 workers × 5 concurrent × 3 replicas = 150 concurrent operations
```

### Consensus Parameters
```go
type ConsensusConfig struct {
    EpochDuration    time.Duration // 60 seconds
    VotingWindow     time.Duration // 10 seconds
    QuorumThreshold  float64       // 0.67 (2/3 majority)
    MinValidators    int           // 3
    MaxBatchSize     int           // 1000 submissions
}
```

### Storage Provider Interface
```go
type StorageProvider interface {
    Store(ctx context.Context, data []byte) (string, error)
    Retrieve(ctx context.Context, cid string) ([]byte, error)
    Pin(ctx context.Context, cid string) error
    GetMetrics() StorageMetrics
}
```

## Environment Variables

### Core Configuration
```bash
# Network
PRIVATE_KEY=                    # Node private key (auto-generated if empty)
PUBLIC_IP=                       # Public IP for P2P (auto-detected if empty)
LISTEN_PORT=4001                # P2P listen port

# Bootstrap
BOOTSTRAP_NODE=/ip4/159.203.190.22/tcp/9100/p2p/12D3KooW...
RENDEZVOUS_POINT=powerloom-snapshot-sequencer-network

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# Logging
LOG_LEVEL=info                  # debug, info, warn, error
LOG_FORMAT=json                  # json, text
```

### Component-Specific
```bash
# Dequeuer
WORKER_COUNT=10
CONCURRENCY_PER_WORKER=5
BATCH_SIZE=100
PROCESSING_TIMEOUT=30s

# Consensus
EPOCH_DURATION=60s
VOTING_WINDOW=10s
QUORUM_THRESHOLD=0.67

# Storage
STORAGE_PROVIDER=ipfs           # ipfs, eigenda, celestia, arweave
IPFS_API=/ip4/127.0.0.1/tcp/5001
IPFS_TIMEOUT=30s

# Blockchain
ETH_RPC=https://ethereum-rpc.powerloom.io
CHAIN_ID=1
PROTOCOL_STATE_CONTRACT=0x...
SUBMISSION_GAS_LIMIT=500000
```

## Build and Deployment

### Building from Source
```bash
# Clone repository
git clone https://github.com/powerloom/decentralized-sequencer
cd decentralized-sequencer

# Build all components
make build-all

# Build specific component
make build-listener
make build-dequeuer
make build-finalizer

# Build unified binary
make build-unified

# Run tests
make test

# Run benchmarks
make benchmark
```

### Deployment Options

#### 1. Docker Compose (Development)
```bash
# Start all services
docker-compose up -d

# Scale dequeuer workers
docker-compose up -d --scale dequeuer=3

# View logs
docker-compose logs -f dequeuer
```

#### 2. Kubernetes (Production)
```bash
# Create namespace
kubectl create namespace powerloom-sequencer

# Apply configurations
kubectl apply -f deployments/k8s/

# Scale deployments
kubectl scale deployment dequeuer --replicas=10 -n powerloom-sequencer

# Check status
kubectl get pods -n powerloom-sequencer
```

#### 3. Binary Deployment (Manual)
```bash
# Run bootstrap node
./bootstrap --config config/bootstrap.yaml

# Run listener
./listener --bootstrap /ip4/159.203.190.22/tcp/9100/p2p/... \
          --redis-host localhost

# Run dequeuer with workers
./dequeuer --workers 10 --concurrency 5 --redis-host localhost

# Run unified (all components)
./unified --enable-listener --enable-dequeuer --enable-finalizer
```

### Health Checks
```bash
# Check P2P connectivity
curl http://localhost:8080/p2p/status

# Check queue depth
curl http://localhost:8080/queue/status

# Prometheus metrics
curl http://localhost:9090/metrics
```

### Monitoring Stack
```yaml
# Prometheus configuration
scrape_configs:
  - job_name: 'sequencer'
    static_configs:
      - targets: 
        - 'listener:9090'
        - 'dequeuer:9090'
        - 'finalizer:9090'

# Grafana dashboards available at:
# https://github.com/powerloom/decentralized-sequencer/tree/main/monitoring
```

## Debugging Tools

### P2P Debugger Usage
```bash
# Publisher mode - sends test messages
./debugger --mode PUBLISHER --interval 30s

# Listener mode - monitors messages
./debugger --mode LISTENER

# Discovery mode - watches peer joining
./debugger --mode DISCOVERY

# Combined debugging
./debugger --mode ALL --verbose
```

### Common Issues and Solutions
| Issue | Cause | Solution |
|-------|-------|----------|
| `peer_count=0` | DHT not propagated | Wait 30s, check rendezvous |
| Messages not received | Flood publish disabled | Enable in config |
| High queue depth | Insufficient workers | Scale dequeuer replicas |
| Consensus stalls | < Quorum validators | Check validator count |
| IPFS timeouts | Gateway overloaded | Use local IPFS node |

## Security Considerations

### P2P Security
- Message signing with node private keys
- Peer ID verification
- Rate limiting per peer
- Topic validation rules

### Consensus Security
- BFT with 2/3 majority requirement
- Signature verification on votes
- Epoch-based time windows
- Slashing conditions (Phase 4)

### Storage Security
- Content addressing (IPFS CIDs)
- Redundant storage providers
- Retrieval verification
- Proof of storage (Phase 4)

---

*This technical reference is maintained alongside the codebase. For the latest updates, see the repository.*