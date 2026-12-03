<div align="center">

# Crimson Cloud

**Fault-tolerant distributed file storage**

C++17 · HTTP / TCP · gRPC · Primary-backup replication · WAL · Docker

*A project showcase by Yutong Li. Demo materials and recorded results only; the distributed system source is not published here.*

![Crimson Cloud architecture and local benchmark overview](overview.svg)

</div>

## Overview

Crimson Cloud is a C++17 distributed file-storage project with a browser-based drive. It combines three HTTP frontends, a coordinator, and six storage processes organized into two primary-backup replica groups.

The project explores request routing, shared authentication state, data partitioning, replication, and recovery after process crashes. An admin console in the full local system supports node inspection, data inspection, and controlled fault experiments.

## Try the demo

The interactive online demo is available through a link shared directly by the owner. The address is omitted here to keep the portfolio shared by direct link.

1. Start a guest session — no account or password needed.
2. Upload a small file, or choose **Try a sample file**.
3. Create a folder and browse your files.
4. Download a file to verify its contents, then delete it when finished.

File bytes pass through the actual C++ frontends and replicated KV backend. A small gateway provides temporary guest sessions and enforces limits. A separate architecture walkthrough illustrates routing and failure handling; it is not a live cluster monitor.

**Free demo limits:** 2 MiB per file, 8 MiB per visitor, and a one-hour session. Storage is temporary and can disappear earlier after a host sleep, restart, or deployment. All service processes share one container. Public visitors cannot access admin, fault-injection, or email endpoints.

**Online validation:** browser upload/download byte equality; a 1.5 MiB binary round trip through the website; independent guest spaces; folder deletion; quota enforcement.

## How it works

File upload and download are the user-facing application. The systems work underneath includes:

| Component | Purpose |
| --- | --- |
| Round-robin redirect gateway | Distribute new requests across three HTTP frontends. |
| Shared KV-backed sessions | Let another frontend recognize the same authenticated session. |
| Tablet routing and coordinator | Map a row key to its storage group and locate the current primary. |
| Primary-backup replication | Maintain copies of stored data across storage processes. |
| Write-ahead log and checkpoints | Recover stored state after a process crash when its data files remain available. |
| Admin console | Inspect nodes and data, and exercise controlled process failures in the full local system. |

The live file demo demonstrates the real data path. The architecture simulation explains that path and illustrates failure handling; its animations are not live cluster telemetry. The recorded tests provide separate performance and recovery evidence.

## Architecture walkthrough

The images below show an **interactive architecture simulation**, created to explain the real system. They are not screenshots of a live cluster monitor. The measurements in the next section were recorded separately against the actual C++ implementation.

1. **Route the request.** The gateway issues an HTTP 302 redirect to an available frontend. New arrivals rotate across the frontends.
2. **Resolve identity and location.** The frontend checks shared session state. A row-key hash identifies a tablet; the coordinator resolves its replica group and primary.
3. **Persist and replicate.** The primary writes its WAL, applies the mutation, and propagates it to backups.
4. **Respond.** The frontend returns the result to the browser.
5. **Exercise a failure.** If a primary process stops, the coordinator selects a surviving replica. A restarted node restores its checkpoint, replays later log records, and synchronizes with its peers.

![Request-routing walkthrough](request-demo.jpg)

![Illustrated primary failure and replacement](failure-demo.jpg)

## Performance & recovery

Recorded **December 2, 2026**, using 400 warmed persistent connections, one outstanding request per connection, and no application retries. Both tests used 1 KiB values and ran for 60 seconds. HTTP response bodies were compared byte for byte.

| Measurement | HTTP file downloads | Mixed KV workload |
| --- | ---: | ---: |
| Concurrent active connections | 400 | 400 |
| Successful operations | 1,487,486 | 799,205 |
| Throughput | 24,785.40 requests/sec | 13,290.08 operations/sec |
| Error count | 0 | 0 |
| Workload | 12 files, one shared test account | 80% GET / 20% PUT |
| HTTP P95 / P99 | 18.50 / 24.08 ms | — |

[Download the machine-readable benchmark summary](benchmarks.json).

**Environment:** one Docker container on macOS ARM64; 14 logical CPUs and approximately 7.65 GiB allocated to the Docker VM. The coordinator, six storage processes, three frontends, redirect gateway, and Python load generator were colocated. Data used a host-mounted directory, not a tmpfs. WAL fsync was enabled; checkpoints ran every 15 seconds.

These finite-duration local tests establish the measured behavior in this environment. They do not establish multi-host production capacity, internet latency, or long-running availability.

A separate process-crash experiment recorded **3.86 seconds** from killing the primary to a successful new write. Restart/recovery checks also verified stored data.

## Engineering tradeoffs

- A redirect gateway keeps the data path direct, but is different from a reverse proxy forwarding every request.
- Shared sessions allow frontend substitution; this does not make the storage layer stateless.
- Tablets partition row-key space; a replica group stores multiple copies for the tablets assigned to it.
- WAL and checkpoints support disk recovery; replication supports recovery from a process failure. They solve related but different problems.
- The coordinator is a single point of failure. The implementation has no Raft consensus or epoch-based fencing. A failed replication attempt may leave a partial write; arbitrary network-partition safety is not claimed.

## Repository contents

This repository contains a visual overview, demonstration screenshots, this project description, and a benchmark summary. It does **not** include the C++ server source, credentials, user files, or a live backend service.
