# HTTP/3 Validation Stack

A complete Docker Compose environment to validate and benchmark HTTP/3 (QUIC) across a full observability stack: **Grafana + Prometheus + Node Exporter + Loki + Tempo**.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        HOST MACHINE                                 │
│                                                                     │
│   Ports: 3000(tcp+udp) 9090(tcp+udp) 9100(tcp+udp)                  │
│          3100(tcp+udp) 3200(tcp+udp) 4317 4318 6565                 │
│                                                                     │
│ ┌─────────────────────── Docker Network: h3net ───────────────────┐ │
│ │                        172.30.0.0/24                            │ │
│ │                                                                 │ │
│ │  ┌──────────────────────────────────────────────────────────┐   │ │
│ │  │              CADDY (HTTP/3 Gateway)                      │   │ │
│ │  │              172.30.0.10                                 │   │ │
│ │  │                                                          │   │ │
│ │  │   :3000 ─── HTTPS/H3 ──► Grafana    (TLS 1.3)            │   │ │
│ │  │   :9090 ─── HTTPS/H3 ──► Prometheus (TLS 1.3)            │   │ │
│ │  │   :9100 ─── HTTPS/H3 ──► Node Exp   (TLS 1.3)            │   │ │
│ │  │   :3100 ─── HTTPS/H3 ──► Loki       (HTTP)               │   │ │
│ │  │   :3200 ─── HTTPS/H3 ──► Tempo      (HTTP)               │   │ │
│ │  │   :2019 ─── Metrics endpoint                             │   │ │
│ │  │                                                          │   │ │
│ │  │   ┌──────────────────────────────────────────────┐       │   │ │
│ │  │   │  CHAOS (shares Caddy network namespace)      │       │   │ │
│ │  │   │  tc netem: 10% loss, 50ms delay, 10s cycle   │       │   │ │
│ │  │   └──────────────────────────────────────────────┘       │   │ │
│ │  └──────────────────────────────────────────────────────────┘   │ │
│ │                              │                                  │ │
│ │          ┌───────────────────┼───────────────────┐              │ │
│ │          │                   │                   │              │ │
│ │          ▼                   ▼                   ▼              │ │
│ │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐       │ │
│ │  │   Grafana    │  │  Prometheus  │  │  Node Exporter   │       │ │
│ │  │  .0.40:3001  │  │  .0.20:9091  │  │   .0.30:9100     │       │ │
│ │  │  HTTPS/TLS   │  │  HTTPS/TLS   │  │   HTTPS/TLS      │       │ │
│ │  └──────┬───────┘  └──────┬───────┘  └──────────────────┘       │ │
│ │         │                 │                                     │ │
│ │         │  ┌──────────────┘                                     │ │
│ │         │  │  scrapes via HTTPS                                 │ │
│ │         ▼  ▼                                                    │ │
│ │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐       │ │
│ │  │    Loki      │  │    Tempo     │  │  OTEL Collector  │       │ │
│ │  │  .0.50:3101  │  │  .0.60:3201  │  │  .0.80:4317/4318 │       │ │
│ │  └──────────────┘  └──────────────┘  └──────────────────┘       │ │
│ │         ▲                 ▲                   ▲                 │ │
│ │         │                 │                   │                 │ │
│ │  ┌──────────────┐         │                   │                 │ │
│ │  │   Promtail   │         │                   │                 │ │
│ │  │  .0.70       │    traces via OTLP    traces from Grafana     │ │
│ │  │  ships logs  │         │                   │                 │ │
│ │  └──────────────┘         │                   │                 │ │
│ │                           │                                     │ │
│ │  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐      │ │
│ │  │     k6       │  │  k6-trigger  │  │  HTTP/3 Validator │      │ │
│ │  │  .0.90       │  │  .0.110:6565 │  │  .0.100           │      │ │
│ │  │  benchmarks  │  │  webhook API │  │  curl --http3     │      │ │
│ │  └──────────────┘  └──────────────┘  └───────────────────┘      │ │
│ │                                                                 │ │
│ └─────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

## Protocol Data Flow

```
Client Request                          Backend Service
     │                                       │
     │  ── HTTP/3 (QUIC/UDP) ──►             │
     │         or                            │
     │  ── HTTP/2 (TCP/TLS) ──►   CADDY      │  ── HTTPS (TLS 1.3) ──►
     │         or                 Gateway    │
     │  ── HTTP/1.1 (TCP/TLS) ──►            │
     │                                       │
     │  ◄── Alt-Svc: h3=":port" ──           │
     │      (advertises HTTP/3)              │
```

## Quick Start

### Prerequisites

- Docker & Docker Compose v2
- `make` (optional, for convenience targets)
- ~2GB free RAM

### 1. Clone & Enter

```bash
git clone <repository-url> http3_validation_docker
cd http3_validation_docker
```

### 2. Generate TLS Certificates

```bash
make certs
# or manually:
chmod +x certs/generate-certs.sh && cd certs && ./generate-certs.sh && cd ..
```

Generates a root CA + per-service certificates with Docker DNS SANs for:
prometheus, grafana, node-exporter, loki, tempo, caddy, otel-collector, promtail, k6.

### 3. Build k6 with HTTP/3 Support

The official `grafana/k6` image does **not** include HTTP/3 (QUIC) support. You must build from source:

```bash
# Clone k6 source (if you don't have it)
git clone https://github.com/grafana/k6.git /path/to/k6

# Build the Docker image with QUIC support
docker build -t k6:http3 /path/to/k6
```

The `docker-compose.yml` references `image: k6:http3` — this image includes `quic-go` for real HTTP/3 over UDP.

### 4. Start the Stack

```bash
make up
# or:
docker compose up -d
```

Wait for all services to become healthy (~30s):

```bash
docker compose ps
```

### 5. Access Services

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | https://localhost:3000 | admin / admin123 |
| Prometheus | https://localhost:9090 | - |
| Node Exporter | https://localhost:9100 | - |
| Loki | https://localhost:3100 | - |
| Tempo | https://localhost:3200 | - |

All accessible via HTTP/3 through Caddy gateway (both TCP and UDP ports exposed).

## Benchmarks

### Protocol Comparison (HTTP/1.1 vs HTTP/2 vs HTTP/3)

Three k6 scripts in `k6/scripts/` test each protocol with identical parameters:
- **20 VUs**, **30 seconds**, same Prometheus query endpoint (~10KB response)

```bash
# Run all three protocols sequentially
make benchmark-http1
make benchmark-http2
make benchmark-http3
```

Or manually:

```bash
# HTTP/1.1
docker compose run --rm \
  -e K6_PROMETHEUS_RW_SERVER_URL=https://prometheus:9091/api/v1/write \
  -e K6_PROMETHEUS_RW_TREND_AS_NATIVE_HISTOGRAM=true \
  -e K6_PROMETHEUS_RW_TLS_CA_CERT=/certs/ca.crt \
  -e K6_PROMETHEUS_RW_INSECURE_SKIP_TLS_VERIFY=true \
  -e K6_OUT=experimental-prometheus-rw \
  k6 run /scripts/bench_http1.js

# HTTP/2
docker compose run --rm \
  -e K6_PROMETHEUS_RW_SERVER_URL=https://prometheus:9091/api/v1/write \
  -e K6_PROMETHEUS_RW_TREND_AS_NATIVE_HISTOGRAM=true \
  -e K6_PROMETHEUS_RW_TLS_CA_CERT=/certs/ca.crt \
  -e K6_PROMETHEUS_RW_INSECURE_SKIP_TLS_VERIFY=true \
  -e K6_OUT=experimental-prometheus-rw \
  k6 run /scripts/bench_http2.js

# HTTP/3 (QUIC)
docker compose run --rm \
  -e K6_PROMETHEUS_RW_SERVER_URL=https://prometheus:9091/api/v1/write \
  -e K6_PROMETHEUS_RW_TREND_AS_NATIVE_HISTOGRAM=true \
  -e K6_PROMETHEUS_RW_TLS_CA_CERT=/certs/ca.crt \
  -e K6_PROMETHEUS_RW_INSECURE_SKIP_TLS_VERIFY=true \
  -e K6_OUT=experimental-prometheus-rw \
  k6 run /scripts/bench_http3.js
```

### Packet Loss Testing

Start the chaos container to inject network degradation on Caddy's interface:

```bash
# Start chaos (10% packet loss, 50ms delay, cycles every 10s)
make chaos-start

# Custom values
LOSS_PCT=20 DELAY_MS=100 CYCLE_SEC=5 make chaos-start

# Stop chaos
make chaos-stop

# View chaos logs
make logs-chaos
```

### Full Comparison Benchmark

```bash
# Runs baseline + packet-loss tests with automated comparison report
make benchmark-compare
```

## Benchmark Results

### Test Configuration

| Parameter | Value |
|-----------|-------|
| **VUs** | 20 concurrent |
| **Duration** | 30 seconds per test |
| **Endpoint** | Prometheus query API (~10KB JSON response) |
| **Query** | `node_scrape_collector_duration_seconds` |
| **k6 Image** | Custom build with quic-go (HTTP/3) |
| **Chaos** | 10% packet loss, 50ms delay, 10s ON/OFF cycle |

### Baseline — Clean Network (No Packet Loss)

```
┌─────────────────┬────────────┬────────────┬────────────────┐
│     Metric      │  HTTP/1.1  │   HTTP/2   │  HTTP/3 (QUIC) │
├─────────────────┼────────────┼────────────┼────────────────┤
│ Total Requests  │   113,599  │   113,132  │     109,974    │
│ Requests/sec    │   3,786/s  │   3,770/s  │      3,665/s   │
│ Avg Latency     │   5.20 ms  │   5.23 ms  │      5.38 ms   │
│ P50 Latency     │   4.96 ms  │   5.01 ms  │      5.16 ms   │
│ P90 Latency     │   8.24 ms  │   8.28 ms  │      8.47 ms   │
│ P95 Latency     │   9.58 ms  │   9.61 ms  │      9.71 ms   │
│ Max Latency     │  51.55 ms  │  29.83 ms  │     38.11 ms   │
│ Success Rate    │     100%   │     100%   │       100%     │
│ Throughput      │    39 MB/s │    39 MB/s │      40 MB/s   │
└─────────────────┴────────────┴────────────┴────────────────┘
```

**On a clean network, all three protocols perform nearly identically.** HTTP/3 is ~3% slower due to QUIC running in userspace (quic-go) vs kernel-optimized TCP.

### With Packet Loss — 10% Loss, 50ms Delay

```
┌─────────────────┬────────────┬────────────┬────────────────┐
│     Metric      │  HTTP/1.1  │   HTTP/2   │  HTTP/3 (QUIC) │
├─────────────────┼────────────┼────────────┼────────────────┤
│ Total Requests  │    45,553  │    40,183  │  >>> 53,595 <<<│
│ Requests/sec    │   1,518/s  │   1,339/s  │  >>> 1,767/s<<<│
│ Avg Latency     │  12.96 ms  │  14.75 ms  │  >>> 11.15 ms  │
│ P50 Latency     │   5.06 ms  │   5.12 ms  │      5.24 ms   │
│ P90 Latency     │   8.85 ms  │   9.18 ms  │      9.09 ms   │
│ P95 Latency     │  11.21 ms  │  12.08 ms  │     11.57 ms   │
│ Max Latency     │ 1,120  ms  │ 3,060  ms  │  >>> 836 ms    │
│ Success Rate    │     100%   │     100%   │       100%     │
└─────────────────┴────────────┴────────────┴────────────────┘
```

**HTTP/3 clearly wins under packet loss:**

```
                    Throughput Comparison (with 10% packet loss)

  HTTP/1.1  ████████████████████████████████████░░░░░░░░░░░░░░  45,553 reqs  (-60%)
  HTTP/2    ███████████████████████████████░░░░░░░░░░░░░░░░░░░  40,183 reqs  (-64%)
  HTTP/3    █████████████████████████████████████████████░░░░░░  53,595 reqs  (-51%)
                                                          ▲
                                                   33% more than HTTP/2
                                                   18% more than HTTP/1.1

                    Max Latency (worst case)

  HTTP/1.1  ████████████████████████████████████░░  1,120 ms
  HTTP/2    ██████████████████████████████████████████████████████████████████████████████████████████████████████  3,060 ms
  HTTP/3    ███████████████████████████░░░░░░░░░░░░    836 ms  ◄── 73% lower than HTTP/2
```

### Why HTTP/3 Wins Under Packet Loss

1. **No Head-of-Line Blocking**: HTTP/2 multiplexes streams over a single TCP connection. When a packet is lost, ALL streams stall waiting for retransmission. HTTP/3 uses QUIC where each stream is independent — only the affected stream waits.

2. **Faster Loss Recovery**: QUIC implements its own loss detection and recovery in userspace, optimized for modern networks. TCP relies on kernel-level retransmission timers that can be conservative.

3. **0-RTT Connection Resumption**: QUIC can resume connections without a full handshake, reducing reconnection overhead after packet loss causes connection issues.

4. **Per-Stream Flow Control**: QUIC applies flow control per-stream rather than per-connection, preventing a single slow stream from blocking others.

## Grafana Dashboards

Four auto-provisioned dashboards:

| Dashboard | Path | Description |
|-----------|------|-------------|
| **k6 Results** | `https://localhost:3000/d/k6-results` | Benchmark comparison — latency percentiles, RPS, body size |
| **HTTP/3 Validation** | `https://localhost:3000/d/http3-validation` | Protocol analysis, UDP vs TCP ratios, Caddy gateway metrics |
| **Node Exporter** | `https://localhost:3000/d/node-exporter` | System & network metrics, TCP states, UDP datagrams |
| **Network TCP/UDP** | `https://localhost:3000/d/network-tcp-udp` | Deep-dive TCP connections/retransmits, UDP errors |

## Validate HTTP/3

```bash
# Full validation suite (8 tests)
make validate

# Quick check
make validate-quick
```

The validator checks: TLS certs, HTTPS connectivity, `Alt-Svc` headers, HTTP/3 direct connection (curl --http3), UDP ports, protocol headers, backend TLS, and end-to-end data flow.

## Makefile Targets

```
make certs              # Generate TLS certificates
make up                 # Start the stack
make down               # Stop and remove everything
make restart            # Restart all services
make status             # Show container status
make logs               # Tail all logs
make validate           # Run HTTP/3 validation suite
make benchmark-baseline # Run baseline k6 benchmark (multi-endpoint)
make benchmark-loss     # Run k6 benchmark with packet loss
make benchmark-compare  # Run both and generate comparison report
make chaos-start        # Start packet loss injection
make chaos-stop         # Stop packet loss injection
make logs-chaos         # View chaos container logs
make clean              # Full cleanup (containers + volumes + certs)
```

## Project Structure

```
http3_validation_docker/
├── docker-compose.yml          # All services with static IPs
├── Makefile                    # Convenience targets
├── caddy/
│   └── Caddyfile               # HTTP/3 reverse proxy config
├── certs/
│   ├── generate-certs.sh       # CA + per-service cert generator
│   ├── ca.crt / ca.key         # Root CA (generated)
│   └── *.crt / *.key           # Service certs (generated)
├── prometheus/
│   ├── prometheus.yml           # Scrape configs (all HTTPS)
│   ├── web-config.yml           # TLS server config
│   └── recording-rules.yml      # HTTP/3 + network rules
├── node-exporter/
│   └── web-config.yml           # TLS server config
├── grafana/
│   ├── grafana.ini              # HTTPS, OTEL tracing
│   └── provisioning/
│       ├── datasources/         # Prometheus, Loki, Tempo (auto)
│       └── dashboards/          # 4 JSON dashboards (auto)
├── loki/
│   └── loki-config.yml          # Log aggregation config
├── tempo/
│   └── tempo-config.yml         # Distributed tracing config
├── promtail/
│   └── promtail-config.yml      # Docker log shipping
├── otel-collector/
│   └── otel-config.yml          # OTLP receiver + exporters
├── k6/
│   └── scripts/
│       ├── bench_http1.js       # HTTP/1.1 benchmark
│       ├── bench_http2.js       # HTTP/2 benchmark
│       ├── bench_http3.js       # HTTP/3 (QUIC) benchmark
│       └── http3-benchmark.js   # Multi-endpoint benchmark
├── validator/
│   ├── Dockerfile               # curl with HTTP/3 support
│   └── validate.sh              # 8-test validation suite
└── scripts/
    ├── run-comparison.sh        # Baseline vs loss comparison
    └── trigger-benchmark.sh     # Webhook trigger for k6
```

## Troubleshooting

**k6 shows `unknown field "http3"` warning:**
You're using the official `grafana/k6` image which doesn't include QUIC. Build from source: `docker build -t k6:http3 /path/to/k6`

**Prometheus health check fails:**
Don't set `min_version: TLS13` in `web-config.yml` — the `wget` binary in the Prometheus container only supports TLS 1.2.

**node-exporter crashes with rslave error on macOS:**
Don't mount `- /:/host:ro,rslave` — macOS Docker doesn't support slave mounts. The config already excludes this.

**k6 metrics not appearing in Prometheus:**
Ensure `--enable-feature=native-histograms` is set in Prometheus command. Required for k6's `K6_PROMETHEUS_RW_TREND_AS_NATIVE_HISTOGRAM=true`.

**QUIC buffer size warning:**
The `failed to sufficiently increase receive buffer size` message from quic-go is cosmetic. To fix inside containers: `sysctl -w net.core.rmem_max=7500000` (requires privileged mode).
# docker_quic_http3_benchmark
