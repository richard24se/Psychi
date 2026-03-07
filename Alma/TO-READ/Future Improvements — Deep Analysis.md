

> **Sthenos** — A Go-powered, Starlark-scripted load testing tool.
> This document is the result of a **deep analysis** of the entire codebase, covering all Go packages (`bridge`, `cmd`, `runtime`, `scripting`, `stats`), every example script, test infrastructure, CI/CD pipelines, PyPI packaging, and existing documentation.

---

## Table of Contents

1. [Current State Summary](#1-current-state-summary)
2. [New Features to Include](#2-new-features-to-include)
3. [Architecture Improvements](#3-architecture-improvements)
4. [Code Quality & Technical Debt](#4-code-quality--technical-debt)
5. [Testing & CI/CD](#5-testing--cicd)
6. [Documentation & DX](#6-documentation--dx)
7. [Ecosystem & Distribution](#7-ecosystem--distribution)
8. [Priority Matrix](#8-priority-matrix)

---

## 1. Current State Summary

### ✅ What's Working Well

| Area | Status |
|:---|:---|
| Core HTTP engine (`GET/POST/PUT/DELETE/PATCH/HEAD/OPTIONS`) | Solid |
| Starlark scripting with Python-like syntax | Working |
| VU concurrency via Goroutines | High performance |
| Stages (ramp up/down) | Implemented |
| Thresholds (p95, rate, etc.) | Implemented |
| Checks (response validation) | Implemented |
| Setup/Teardown lifecycle | Implemented |
| JSON auto-serialization (`json={...}`) | Implemented |
| Query param encoding (`query={...}`) | Implemented |
| Console progress bar (ANSI) | Working |
| JSON export (`--out json=file`) | Implemented |
| Zero-allocation body reading (reservoir sampling) | Optimized |
| E2E test suite with auto-server lifecycle | Working |
| Unit tests for all packages | ~80% coverage |
| PyPI distribution with bundled binaries | Working |
| GitHub Actions CI for multi-platform builds | Configured |

### ❌ Key Gaps (vs. k6/Locust)

| Area | Gap |
|:---|:---|
| **Protocol support** | Only HTTP/1.1 — No WebSocket, gRPC, HTTP/2, TCP/UDP |
| **Scenarios/Executors** | Only `constant-vus` and `ramping-vus` |
| **Output backends** | Only JSON file — No Prometheus, InfluxDB, CSV, OTLP |
| **Cookie jar** | No automatic cookie handling per VU |
| **Tagging** | No metric tagging/grouping |
| **Config file** | No `config.json` / `config.toml` support |
| **Extensions** | No plugin system |
| **Distributed execution** | Single-node only |
| **Web dashboard** | No real-time UI |
| **Custom metrics** | No user-defined counters/gauges/trends API |

---

## 2. New Features to Include

### 🔴 High Priority

#### 2.1 Advanced Executors / Scenarios

**Why:** Current execution model only supports `constant-vus` and `ramping-vus`. Real-world load tests need arrival-rate models and shared iterations.

**Features to add:**
- `shared-iterations` — Distribute N total iterations across VUs
- `per-vu-iterations` — Each VU executes N iterations then stops
- `constant-arrival-rate` — Maintain a fixed request rate regardless of response time
- `ramping-arrival-rate` — Ramp the request rate up/down over time
- `externally-controlled` — REST API to control VU count during execution

**Impact:** This is the single biggest feature gap vs. k6.

---

#### 2.2 Multiple Output Backends

**Why:** JSON-only export severely limits CI/CD integration and observability.

**Backends to implement:**
| Backend | Protocol | Use Case |
|:---|:---|:---|
| **CSV** | File | Excel/Sheets analysis |
| **Prometheus Remote Write** | HTTP | Grafana dashboards |
| **InfluxDB** | HTTP | Time-series storage |
| **OpenTelemetry (OTLP)** | gRPC/HTTP | Cloud-native observability |
| **StatsD** | UDP | Legacy monitoring systems |

**Architecture suggestion:** Create an `output` package with a `Writer` interface:
```go
type OutputWriter interface {
    Init(config map[string]string) error
    WriteMetric(name string, value float64, tags map[string]string, ts time.Time) error
    Flush() error
    Close() error
}
```
Register writers via `--out prometheus=localhost:9090`, `--out csv=report.csv`.

---

#### 2.3 Cookie Jar (Automatic Cookie Handling)

**Why:** Session-based web apps rely on cookies. Currently, users must manually extract and pass `Set-Cookie` headers.

**Implementation:**
- Add a per-VU `http.CookieJar` to the HTTP client in `bridge/http.go`
- Auto-persist cookies across requests within a single VU iteration
- Add `http.cookie_jar_per_vu()` option to enable/disable

---

#### 2.4 Metric Tags & Groups

**Why:** Without tags, all requests are bucketed together. You can't compare `/api/login` vs `/api/checkout` latency.

**Implementation:**
- Add `tags` kwarg to HTTP methods: `http.get(url, tags={"name": "login"})`
- Add `group("checkout")` context manager for auto-tagging
- Store tags in `stats.HTTPTimings` and filter during reporting

---

#### 2.5 Config File Support

**Why:** Complex test configurations shouldn't require long CLI commands.

**Implementation:**
- Support `sthenos.config.json` and `sthenos.config.toml` in the working directory
- Merge precedence: CLI flags > config file > script `options` > defaults
- Add `--config path/to/config.toml` flag

---

### 🟡 Medium Priority

#### 2.6 WebSocket Protocol Support

**Why:** Modern applications heavily use WebSocket for real-time features (chat, dashboards, notifications).

**API proposal:**
```python
from sthenos import ws

def default():
    conn = ws.connect("ws://localhost:8080/ws")
    conn.send("hello")
    msg = conn.receive()
    check(msg, {"is pong": lambda m: m == "pong"})
    conn.close()
```

---

#### 2.7 gRPC Protocol Support

**Why:** Many microservice architectures use gRPC. Without it, Sthenos can't test a significant portion of modern backends.

**Implementation:**
- Add `grpc` bridge module using `google.golang.org/grpc`
- Support proto file loading and reflection API
- API: `grpc.invoke("service/Method", request_dict)`

---

#### 2.8 HTTP/2 Support

**Why:** Many APIs now default to HTTP/2. Go's `net/http` already supports it, but the current `http.DefaultClient` may not negotiate it properly.

**Fix:** Configure `http.Transport` with `ForceAttemptHTTP2: true` and optionally `http2.Transport`.

---

#### 2.9 Custom Metrics API

**Why:** Users need domain-specific metrics beyond HTTP. E.g., "login success rate", "cart abandonment rate".

**API proposal:**
```python
from sthenos import Counter, Gauge, Trend

error_counter = Counter("custom_errors")
queue_depth = Gauge("queue_depth")
response_trend = Trend("api_response")

def default():
    error_counter.add(1)
    queue_depth.set(42)
    response_trend.add(150.5)
```

---

#### 2.10 `handle_summary()` Hook

**Why:** k6's `handleSummary()` allows custom report generation (HTML, Slack, email).

**Implementation:**
- If script defines `handle_summary(data)`, call it after all VUs finish
- Pass the full metrics dictionary to the function
- Return dict of `{"filename": "content"}` for file output

---

#### 2.11 Response Body JSON Parsing

**Why:** Currently `res.body` returns a string. Users must manually parse JSON.

**Feature:**
- Add `res.json()` method to `HTTPResponse` in `bridge/http.go`
- Auto-parse JSON body into a Starlark dict
- Cache result on first access

---

#### 2.12 Request Timeout Configuration

**Why:** Currently no way to set per-request or global timeouts. Slow responses can hang VUs.

**Implementation:**
- Add `timeout` kwarg: `http.get(url, timeout=5)`
- Add `options.timeout` for global default
- Use `context.WithTimeout` in `executeRequest`

---

### 🟢 Low Priority

#### 2.13 Distributed Execution

Orchestrate tests across multiple nodes for massive scale.
- Master/Worker architecture via gRPC or REST
- Central metrics aggregation
- CLI: `sthenos cloud run --workers 5 script.py`

#### 2.14 Real-Time Web Dashboard

Live monitoring during test execution.
- Embedded HTTP server serving a SPA
- WebSocket stream for real-time metrics
- Charts: RPS, latency percentiles, VU count, error rate

#### 2.15 `SharedArray` / `SharedData` Structures

Data sharing between VUs without duplication.
```python
from sthenos import SharedArray
users = SharedArray("users", lambda: open("users.csv").readlines())
```

#### 2.16 File Uploads (Multipart Form)

Support `multipart/form-data` for file upload tests.
```python
http.post(url, files={"avatar": open("photo.jpg")})
```

#### 2.17 `group()` Function for Logical Grouping

Group related requests for isolated metrics:
```python
from sthenos import group

def default():
    with group("Login Flow"):
        http.get("/login")
        http.post("/auth", json={"user": "admin"})
```

#### 2.18 Dynamic VU Scaling via REST API

Externally control the running test:
```
POST /api/v1/status    → {"vus": 50, "paused": false}
PATCH /api/v1/vus      → {"count": 100}
```

---

## 3. Architecture Improvements

### 3.1 Refactor Duplicated Stats Logic

**Problem:** `collector.go` and `json_exporter.go` both duplicate `calcStatsFromSorted`, `extractAndCalc`, and percentile logic.

**Fix:** Extract shared calculation logic into a `stats/calc.go` utility file used by both the console printer and the JSON exporter.

### 3.2 Connection Pooling & HTTP Client Per-VU

**Problem:** All VUs share `http.DefaultClient`. Under extreme load, connection contention occurs.

**Fix:**
- Create a configured `*http.Client` per VU with proper `Transport` settings
- Add connection pool limits (`MaxIdleConnsPerHost`, `MaxConnsPerHost`)
- Support `keep-alive` disable option for testing connection creation overhead

### 3.3 Context Propagation

**Problem:** The scheduler uses raw channels for lifecycle control. Go's `context.Context` is the idiomatic approach.

**Fix:** Replace `stop chan struct{}` with `context.WithCancel` / `context.WithTimeout` for cleaner cancellation, deadline propagation, and eventual tracing integration.

### 3.4 Output Plugin Architecture

**Problem:** The output system is hardcoded to JSON. Adding each new backend requires modifying core logic.

**Fix:** Define an `OutputPlugin` interface and register plugins at startup:
```go
type OutputPlugin interface {
    Name() string
    Start() error
    AddMetricSample(sample MetricSample) error
    Stop() error
}
```

### 3.5 Event-Driven Metrics Pipeline

**Problem:** Current metrics flow uses atomic counters + mutex-locked slices. As more metrics types are added, this becomes complex.

**Fix:** Implement a channel-based metrics pipeline:
```
VU → MetricSample → channel → MetricsEngine → [ConsoleUI, JSON, Prometheus, ...]
```

### 3.6 Structured Logging

**Problem:** The codebase uses `fmt.Printf` for all logging. No log levels, no structured fields.

**Fix:** Integrate `log/slog` (Go 1.21+):
```go
slog.Info("VU started", "vu_id", id, "target", cfg.VUs)
slog.Debug("Request completed", "method", method, "url", url, "status", resp.StatusCode)
```

---

## 4. Code Quality & Technical Debt

### 4.1 Error Handling

| File | Issue |
|:---|:---|
| `scheduler.go:282` | `time.ParseDuration` error silently ignored |
| `scheduler.go:283` | `tgtInt.Int64()` error silently ignored |
| `http.go:223-224` | Starlark key/value casting errors silently dropped |
| `engine.go:111-121` | Threshold parsing errors ignored (nil `ruleList`) |
| `json_exporter.go:147-150` | Iteration durations snapshot includes zero-initialized entries beyond actual count |

### 4.2 Race Conditions

| File | Issue |
|:---|:---|
| `scheduler.go` | `renderProgressBar` closure captures `cfg.VUs` — OK for constant mode, but misleading for stages |
| `engine.go:55` | `ExecFile` uses same thread for Init — concurrent VU thread creation could share state if Init has side effects |

### 4.3 Code Duplication

| Duplicated Logic | Location A | Location B |
|:---|:---|:---|
| `calcStatsFromSorted` | `collector.go:293` | `json_exporter.go:100` |
| `extractAndCalc` | `collector.go:324` | `json_exporter.go:128` |
| `toMs` helper | `collector.go:338` | `json_exporter.go:141` |
| `getPct` inner func | `collector.go:307` | `json_exporter.go:111` |

### 4.4 Deprecated / Dead Code

| Item | Location |
|:---|:---|
| `HTTPModule` (deprecated, returns nil) | `bridge/http.go:28-30` |
| `collectorv1.gobk` (backup file in repo) | `stats/collectorv1.gobk` |
| `params` argument (deprecated) | `bridge/http.go:86` |
| Commented-out header logic | `scheduler.go:116-119` |

### 4.5 Missing Input Validation

| Area | Issue |
|:---|:---|
| **VUs** | No upper bound validation (user could pass `--vus 999999999`) |
| **Duration** | No minimum validation (0s or negative is accepted) |
| **Stage targets** | No validation for negative target values |
| **Environment vars** | No key format validation (empty key, special chars) |

---

## 5. Testing & CI/CD

### 5.1 Increase Test Coverage

| Package | Current | Target | What's Missing |
|:---|:---|:---|:---|
| `bridge` | Good | 95%+ | Edge cases: malformed URLs, huge bodies, timeout scenarios |
| `runtime` | Fair | 90%+ | Integration tests for stages transitions, graceful stop timing |
| `stats` | Good | 95%+ | Boundary tests for reservoir sampling at >100k requests |
| `scripting` | Fair | 90%+ | Error paths: malformed scripts, missing functions |
| `cmd` | Fair | 85%+ | Flag precedence combinations, invalid flag errors |

### 5.2 Benchmark Tests

**Problem:** No Go benchmarks exist. Performance claims are untested.

**Add:**
```go
func BenchmarkAddRequest(b *testing.B) { ... }
func BenchmarkReservoirSampling(b *testing.B) { ... }
func BenchmarkHTTPRequestCreation(b *testing.B) { ... }
func BenchmarkStarlarkExecution(b *testing.B) { ... }
```

### 5.3 Fuzz Testing

Add fuzz tests for critical parsers:
- `parseStages()` — Malformed Starlark dicts
- `evaluateRule()` — Malformed threshold strings
- `createRequest()` — Malformed URLs and headers
- `PreProcessScript()` — Edge-case import patterns

### 5.4 CI Pipeline Enhancements

| Improvement | Description |
|:---|:---|
| **Code coverage gates** | Fail PR if coverage drops below 80% |
| **Linting** | Add `golangci-lint` with strict rules |
| **Race detector** | Run `go test -race` in CI |
| **Release automation** | Auto-tag + auto-build + auto-publish on merge to main |
| **Dependency scanning** | Add `dependabot` or `renovate` for Go deps |

---

## 6. Documentation & DX

### 6.1 API Reference Generator

Auto-generate API docs from Go source comments using `godoc` or a custom Starlark→ Markdown generator.

### 6.2 Interactive Playground

Web-based script editor where users can write and preview Sthenos scripts before running locally.

### 6.3 Migration Guide from k6

Side-by-side translation guide for k6 users:
```
k6 Script                  →  Sthenos Script
import http from 'k6/http' →  from sthenos import http
export default function()  →  def default():
```

### 6.4 Contributing Guide

`CONTRIBUTING.md` with:
- Development setup instructions
- Code style guidelines
- How to add a new HTTP method
- How to add a new output backend
- PR template and review process

### 6.5 Changelog

Adopt Keep-a-Changelog format (`CHANGELOG.md`) for version tracking.

---

## 7. Ecosystem & Distribution

### 7.1 Homebrew Formula (macOS)

```bash
brew install sthenos
```

### 7.2 Docker Image

```dockerfile
FROM golang:1.21-alpine AS builder
# ...
FROM scratch
COPY --from=builder /sthenos /usr/local/bin/sthenos
ENTRYPOINT ["sthenos"]
```

### 7.3 Linux Package Managers

- `.deb` for Debian/Ubuntu
- `.rpm` for CentOS/Fedora
- Snap / Flatpak

### 7.4 VS Code Extension

- Syntax highlighting for `.py` Sthenos scripts (Starlark subset)
- Snippets for common patterns (stages, thresholds, checks, lifecycle)
- Inline metric previews

### 7.5 Grafana Dashboard Template

Pre-built Grafana JSON dashboard that works with the Prometheus/InfluxDB output backend.

---

## 8. Priority Matrix

| Priority | Feature/Improvement | Effort | Impact |
|:---|:---|:---|:---|
| 🔴 P0 | Advanced Executors (shared-iterations, arrival-rate) | High | Critical |
| 🔴 P0 | Output Backends (Prometheus, CSV, InfluxDB) | High | Critical |
| 🔴 P0 | Refactor duplicated stats logic | Low | High |
| 🔴 P0 | Structured logging (`slog`) | Medium | High |
| 🟡 P1 | Cookie jar per VU | Medium | High |
| 🟡 P1 | Metric tags & groups | Medium | High |
| 🟡 P1 | Config file support (TOML/JSON) | Low | Medium |
| 🟡 P1 | Custom metrics API | Medium | Medium |
| 🟡 P1 | Response `res.json()` parsing | Low | High |
| 🟡 P1 | Request timeout configuration | Low | High |
| 🟡 P1 | `handle_summary()` hook | Medium | Medium |
| 🟡 P1 | Connection pooling per VU | Medium | High |
| 🟡 P1 | Context propagation | Medium | Medium |
| 🟡 P1 | Benchmark tests | Low | Medium |
| 🟡 P1 | Fix silent error handling | Low | Medium |
| 🟢 P2 | WebSocket support | High | Medium |
| 🟢 P2 | gRPC support | High | Medium |
| 🟢 P2 | HTTP/2 configuration | Low | Medium |
| 🟢 P2 | Output plugin architecture | High | High |
| 🟢 P2 | CI enhancements (lint, race, coverage) | Medium | Medium |
| 🟢 P2 | `group()` function | Medium | Medium |
| 🟢 P2 | Docker image | Low | Medium |
| 🟢 P2 | CONTRIBUTING.md | Low | Medium |
| 🔵 P3 | Distributed execution | Very High | High |
| 🔵 P3 | Web dashboard | Very High | High |
| 🔵 P3 | SharedArray / SharedData | Medium | Medium |
| 🔵 P3 | File uploads (multipart) | Medium | Low |
| 🔵 P3 | Dynamic VU scaling API | High | Medium |
| 🔵 P3 | Homebrew / Linux packages | Medium | Medium |
| 🔵 P3 | VS Code extension | Medium | Low |
| 🔵 P3 | Grafana dashboard template | Low | Medium |

---

> **Generated from deep analysis on 2026-02-20**
> All recommendations based on codebase review: `bridge/`, `cmd/`, `runtime/`, `scripting/`, `stats/`, examples, tests, CI/CD, and documentation.
