# Reliable UDP Protocol with Adaptive Congestion Control

A Python implementation of a reliable file transfer protocol built on top of UDP, featuring TCP-inspired congestion control mechanisms including slow start, congestion avoidance, and fast recovery. The system is evaluated for fairness across competing flows using a Mininet-based dumbbell topology.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Protocol Design](#protocol-design)
- [Congestion Control](#congestion-control)
- [Network Topology](#network-topology)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Experiment & Evaluation](#experiment--evaluation)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [License](#license)

---

## Overview

Standard UDP provides no guarantees for reliability, ordering, or congestion control. This project builds a **reliable transport layer** on top of UDP that ensures:

- **Reliable delivery** — lost packets are detected and retransmitted
- **In-order delivery** — out-of-order packets are buffered and reordered at the receiver
- **Congestion control** — adaptive window-based flow control prevents network overload
- **Fairness** — competing flows share bandwidth equitably, measured via Jain's Fairness Index

The protocol is tested in an emulated network environment using **Mininet** with a dumbbell topology and an **OpenFlow remote controller**.

---

## Architecture

```
┌──────────┐              ┌──────────┐
│  Client   │──── UDP ────│  Server   │
│ (Receiver)│              │ (Sender)  │
└──────────┘              └──────────┘
     │                          │
     │  START signal ──────►    │
     │                          │  Reads file in MSS-sized chunks
     │  ◄────── Data packets    │  Sends within congestion window
     │  Cumulative ACKs ──────► │
     │                          │  Adjusts CWND based on ACKs/timeouts
     │  ◄────── END signal      │
     └──────────────────────────┘
```

- **Server (`p2_server.py`)** — Reads a file and transmits it over UDP with sequence numbers, managing a sliding congestion window.
- **Client (`p2_client.py`)** — Receives packets, buffers out-of-order data, writes in-order data to disk, and sends cumulative ACKs.
- **Experiment (`p2_exp.py`)** — Orchestrates automated experiments over a Mininet dumbbell topology with varying link delays, measuring transfer time and fairness.

---

## Protocol Design

### Packet Format

```
┌──────────────────┬───┬──────────────────────┐
│  Sequence Number  │ | │      Payload          │
│    (ASCII int)    │   │   (up to 1400 bytes)  │
└──────────────────┴───┴──────────────────────┘
```

- **Sequence number** — byte-offset based (increments by MSS per packet)
- **Delimiter** — `|` separates the header from the payload
- **MSS (Maximum Segment Size)** — 1400 bytes

### Reliability Mechanisms

| Mechanism | Description |
|---|---|
| **Cumulative ACKs** | The client sends the next expected sequence number, acknowledging all prior data |
| **Out-of-order buffering** | Packets arriving ahead of the expected sequence are buffered and flushed when gaps are filled |
| **Timeout retransmission** | Unacknowledged packets are retransmitted after an adaptive timeout interval |
| **Fast retransmit** | After 3 duplicate ACKs, the lost packet is immediately retransmitted without waiting for timeout |
| **Connection initiation** | Client sends a `START` signal; retries on timeout until acknowledged |
| **Transfer termination** | Server sends multiple `END` signals to ensure the client receives the completion marker |

### Adaptive Timeout Calculation

The timeout interval is dynamically computed using smoothed RTT estimation (similar to TCP):

```
EstimatedRTT = (1 - α) × EstimatedRTT + α × SampleRTT       (α = 0.25)
DevRTT       = (1 - β) × DevRTT + β × |SampleRTT - EstimatedRTT|  (β = 0.25)
TimeoutInterval = EstimatedRTT + 4 × DevRTT
```

---

## Congestion Control

The sender implements a window-based congestion control algorithm with three phases:

### 1. Slow Start
- **Initial CWND** = 1 segment
- Window **doubles** every round trip (exponential growth)
- Continues until CWND reaches the slow-start threshold (`ssthresh`)

### 2. Congestion Avoidance
- Once CWND ≥ `ssthresh`, window grows **linearly** (+1 per RTT)
- Prevents aggressive growth that could cause congestion

### 3. Fast Recovery (on 3 duplicate ACKs)
- Retransmit the lost packet immediately
- `CWND = CWND / 2`
- `ssthresh = max(ssthresh / 2, 2)`
- Enter congestion avoidance phase

### Timeout Response
- `CWND` reset to **1**
- `ssthresh = max(ssthresh / 2, 2)`
- Restart from slow start phase

---

## Network Topology

The experiment uses a **dumbbell topology** emulated in Mininet:

```
   ┌────┐                                    ┌────┐
   │ C1 │──(5ms)──┐                  ┌──(5ms)──│ S1 │
   └────┘         │                  │         └────┘
                ┌────┐─(5ms/100Mbps)─┌────┐
                │SW1 │───────────────│SW2 │
                └────┘  (bottleneck) └────┘
   ┌────┐         │                  │         ┌────┐
   │ C2 │──(5ms)──┘                  └──(Xms)──│ S2 │
   └────┘                                     └────┘
```

- **C1, C2** — Client hosts (receivers)
- **S1, S2** — Server hosts (senders)
- **SW1, SW2** — OpenFlow switches
- **Bottleneck link** — 100 Mbps bandwidth, 5 ms delay, buffer size of 50,000 packets
- **Variable delay** — The S2↔SW2 link delay varies from 0 ms to 100 ms (in 20 ms steps) to study the impact of asymmetric latency

---

## Getting Started

### Prerequisites

- **Python 3.6+**
- **Mininet** (for running experiments)
- **OpenFlow controller** (e.g., POX, Ryu, or ONOS) — required for switch forwarding in the experiment topology
- A test file named `some_file_of_500kb.txt` (~500 KB) in the project directory

### Installation

```bash
git clone https://github.com/bhukyavenkatamahesh/Reliable-UDP-Protocol-with-Adaptive-Congestion-Control.git
cd Reliable-UDP-Protocol-with-Adaptive-Congestion-Control
```

### Create a Test File

```bash
# Generate a 500 KB test file
dd if=/dev/urandom of=some_file_of_500kb.txt bs=1024 count=500
```

---

## Usage

### Running the Server

```bash
python3 p2_server.py <server_ip> <server_port>
```

**Example:**
```bash
python3 p2_server.py 10.0.0.3 6555
```

### Running the Client

```bash
python3 p2_client.py <server_ip> <server_port> [--pref_outfile <prefix>]
```

**Example:**
```bash
python3 p2_client.py 10.0.0.3 6555 --pref_outfile output_
```

This will save the received file as `output_received_file.txt`.

### Verifying Transfer Integrity

```bash
md5sum some_file_of_500kb.txt
md5sum received_file.txt
```

Both hashes should match, confirming a lossless transfer.

---

## Experiment & Evaluation

### Running the Full Experiment

The experiment script automates multiple trials across varying link delays:

```bash
sudo python3 p2_exp.py
```

> **Note:** Requires root privileges for Mininet. Ensure your OpenFlow controller is running before starting.

### What the Experiment Does

1. Creates a dumbbell topology for each delay configuration (0 ms, 20 ms, 40 ms, 60 ms, 80 ms, 100 ms)
2. Runs **5 iterations** per delay setting
3. Starts two concurrent file transfers (S1→C1 and S2→C2)
4. Measures **transfer completion time** for each flow
5. Computes **MD5 checksums** to verify data integrity
6. Calculates **Jain's Fairness Index (JFI)** across the two flows

### Output

Results are written to `p2_fairness.csv`:

| Column | Description |
|---|---|
| `delay` | Link delay between SW2 and S2 (ms) |
| `md5_hash_1` | MD5 hash of file received by C1 |
| `md5_hash_2` | MD5 hash of file received by C2 |
| `ttc1` | Transfer time for flow 1 (seconds) |
| `ttc2` | Transfer time for flow 2 (seconds) |
| `jfi` | Jain's Fairness Index |

### Jain's Fairness Index

$$JFI = \frac{\left(\sum_{i=1}^{n} x_i\right)^2}{n \cdot \sum_{i=1}^{n} x_i^2}$$

- **JFI = 1.0** → perfectly fair (both flows get equal throughput)
- **JFI → 1/n** → maximally unfair (one flow dominates)

---

## Project Structure

```
.
├── p2_server.py          # Reliable UDP server with congestion control
├── p2_client.py          # Reliable UDP client with out-of-order buffering
├── p2_exp.py             # Mininet experiment runner & fairness evaluation
├── p2_fairness.csv       # Experiment results (generated)
├── some_file_of_500kb.txt # Test file for transfer (user-provided)
├── Server1.log           # Server 1 debug log (generated)
├── Server2.log           # Server 2 debug log (generated)
├── Client1.log           # Client 1 debug log (generated)
├── Client2.log           # Client 2 debug log (generated)
└── README.md             # This file
```

---

## Configuration

Key constants can be adjusted in the source files:

| Parameter | File | Default | Description |
|---|---|---|---|
| `MSS` | server/client | 1400 bytes | Maximum Segment Size |
| `DUP_ACK_THRESHOLD` | server | 3 | Duplicate ACKs before fast retransmit |
| `INITIAL_TIMEOUT` | server | 10.0 s | Initial retransmission timeout |
| `α (Alpha)` | server | 0.25 | EWMA weight for RTT estimation |
| `β (Beta)` | server | 0.25 | EWMA weight for RTT deviation |
| `NUM_ITERATIONS` | experiment | 5 | Trials per delay configuration |
| `delay_list` | experiment | 0–100 ms (step 20) | S2↔SW2 link delays to test |
| `buffer_size` | experiment | 50,000 | Bottleneck link queue size |

---

## License

This project is developed for academic purposes as part of a computer networking course.
