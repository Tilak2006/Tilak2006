# Tilak Jain

I build C++ and systems software, with a focus on correctness, performance, and recovery when things go wrong. My work spans an order-book matching engine, the native layer of an assessment client, and market-data research tools.

I also founded [AMS (Algorithms & Mathematics Society)](https://www.amshq.in/), where we run competitions in quantitative reasoning and systems engineering.

[About me](https://www.amshq.in/team/tilak-jain) · [LinkedIn](https://www.linkedin.com/in/tilak-jain/) · [Codeforces](https://codeforces.com/profile/tee_01)

## Selected engineering work

### [Order-book matching engine](https://github.com/Tilak2006/Order-Book)

A single-threaded C++20 engine for price-time priority matching of limit and market orders.

- Built a flat price ladder, intrusive FIFO queues, a preallocated order pool, and an open-addressing order-ID index. The test suite checks that steady-state operations make no heap allocations.
- Wrote randomized differential tests against a simpler reference book. The suite runs over 1.1 million assertions and caught a market-buy bug that had inflated earlier benchmarks.
- The repository includes build instructions, correctness tests, benchmark conditions, and the correction to those earlier measurements.

### [Access by AMS](https://www.amsaccess.com/)

An assessment platform built with the AMS team. My contributions focus on the Rust/Tauri native layer and backend reliability.

- Implemented Linux and macOS network controls, including privileged-helper communication and rollback after interrupted setup.
- Built event spooling and acknowledgment checkpoints so recordings can recover after disruption, while keeping disk writes off input hooks.
- Worked on the Go/GCP contest backend, including judge-fleet scaling and idempotent submission handling.

### Market-data recording and replay

Python/asyncio and SQLite tooling for recording market data and reproducing paper-strategy decisions.

- Built timestamped recording and replay to inspect what information was available when a decision was made.
- Diagnosed delayed reads caused by SQLite readers skipping uncheckpointed WAL data, and corrected the reader behavior.

## Building AMS

Through [Derive](https://www.amshq.in/derive) and [Ascent](https://www.amshq.in/ascent), I work across problem setting, engineering, partnerships, and contest operations. Derive '26 concluded with in-person finals at IIT Bombay, supported by Jane Street and Qube Research & Technologies.

## Background

B.E. in Information Technology, **Thadomal Shahani Engineering College, University of Mumbai** · 2024–2028.

**Languages:** C++, Rust, Python, Go, C, TypeScript, SQL.

**Working areas:** Linux, concurrency, latency profiling, network controls, SQLite WAL, and data replay.

For C++ and systems engineering opportunities or project collaboration, [reach me on LinkedIn](https://www.linkedin.com/in/tilak-jain/).
