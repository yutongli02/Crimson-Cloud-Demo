<div align="center">

# Crimson Cloud

**Fault-tolerant distributed file storage**

C++17 · HTTP / TCP · gRPC · Primary-backup replication · WAL · Docker

*A project showcase by Yutong Li. Demo materials and recorded results only; the distributed system source is not published here.*

![Crimson Cloud architecture and local benchmark overview](overview.svg)

</div>

## The project

Crimson Cloud combines browser-based file storage with a custom distributed key-value backend. A round-robin gateway redirects clients across three frontends; shared KV-backed sessions let those frontends handle authenticated requests without keeping session identity in one process. Six storage processes form two replica groups, each with a primary and two backups.

The full project includes file management and an admin console for observing node state, inspecting data, and exercising failure scenarios. It also retains webmail/SMTP code; email is outside the current hosted demo and validation scope. Write-ahead logging and periodic checkpoints support recovery after process crashes.

## Live file demo

A hosted, interactive file demo is now available through a link shared directly by the owner. Its URL is intentionally omitted from this public repository.

Visitors can upload and download real files, create folders, browse their own temporary space, and delete files or folders. The demo uses the project's actual C++ HTTP frontends and replicated KV backend. Files are not simulated or stored only in the browser. A small HTTP gateway provides temporary guest sessions and enforces demo limits.

Verified against the deployed service: browser upload/download byte equality, a 1.5 MiB binary file round trip through the website, guest isolation, folder deletion, and quota enforcement.

- **Limits:** 2 MiB per file, 8 MiB per guest, and a one-hour guest session.
- **Temporary storage:** files can disappear earlier when the free service sleeps, restarts, or redeploys. This is not permanent file storage.
- **Hosting:** all cluster processes share one free demo container. This deployment does not demonstrate multi-host resilience, and the 400-connection results below are separate local measurements.
- **Public operations:** file management only. The original admin controls, fault injection, and email endpoints are not exposed through this demo gateway.

## What the project demonstrates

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

## Demo walkthrough

The images below show an **interactive architecture simulation**, created to explain the real system. They are not screenshots of a live cluster monitor. The measurements in the next section were recorded separately against the actual C++ implementation.

1. **Route the request.** The gateway issues an HTTP 302 redirect to an available frontend. New arrivals rotate across the frontends.
2. **Resolve identity and location.** The frontend checks shared session state. A row-key hash identifies a tablet; the coordinator resolves its replica group and primary.
3. **Persist and replicate.** The primary writes its WAL, applies the mutation, and propagates it to backups.
4. **Respond.** The frontend returns the result to the browser.
5. **Exercise a failure.** If a primary process stops, the coordinator selects a surviving replica. A restarted node restores its checkpoint, replays later log records, and synchronizes with its peers.

![Request-routing walkthrough](request-demo.jpg)

![Illustrated primary failure and replacement](failure-demo.jpg)

## Recorded results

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

## Design tradeoffs

- A redirect gateway keeps the data path direct, but is different from a reverse proxy forwarding every request.
- Shared sessions allow frontend substitution; this does not make the storage layer stateless.
- Tablets partition row-key space; a replica group stores multiple copies for the tablets assigned to it.
- WAL and checkpoints support disk recovery; replication supports recovery from a process failure. They solve related but different problems.
- The coordinator is a single point of failure. The implementation has no Raft consensus or epoch-based fencing. A failed replication attempt may leave a partial write; arbitrary network-partition safety is not claimed.

## Repository contents

This repository contains a visual overview, demonstration screenshots, this project description, and a benchmark summary. It does **not** include the C++ server source, credentials, user files, or a live backend service.
