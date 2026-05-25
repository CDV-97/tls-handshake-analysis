# TLS Handshake Analysis

## Overview

This project analyzes the performance of TLS 1.2 and TLS 1.3 by measuring the computational cost of multiple TLS handshakes in a controlled localhost environment.

The project focuses on two experimental approaches:

- Accumulated Handshakes
- Throughput Benchmarking

The experiments were automated using OpenSSL and PowerShell, while the statistical analysis and visualization were performed using Python and Google Colab.

---

# Objectives

- Compare TLS 1.2 and TLS 1.3 performance
- Measure accumulated handshake latency
- Analyze throughput differences
- Study the computational overhead of modern cryptographic mechanisms
- Build a reproducible benchmarking pipeline

---

# Technologies Used

- OpenSSL
- PowerShell
- Python
- Google Colab
- pandas
- matplotlib
- seaborn

---

# Experimental Design

## 1. Accumulated Handshakes

The server remains active while the client repeatedly establishes and closes TLS connections.

Handshake counts tested:

- 1
- 5
- 10
- 20
- 50
- 100

Each configuration was executed 5 times.

Metrics collected:

- Total time
- Average time per handshake

---

## 2. Throughput Benchmark

Using:

```bash
openssl s_time
```

to measure how many TLS connections can be completed in a fixed amount of time.

---

# Cryptographic Concepts

The project uses modern TLS cryptographic mechanisms such as:

- ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)
- Elliptic Curve Cryptography
- Forward Secrecy

These mechanisms are heavily used in TLS 1.3 and contribute to both security and computational overhead.

---

# Repository Structure

```text
tls-handshake-analysis/
│
├── data/
├── results/
├── scripts/
├── README.md
├── requirements.txt
├── cert.pem
└── key.pem
```

---

# Results

The experiments showed that:

- TLS 1.2 achieved slightly better performance in localhost
- TLS 1.3 introduced additional computational overhead
- Both protocols showed approximately linear scaling behavior

This behavior is explained by the absence of real network latency in localhost environments, where cryptographic processing dominates the experiment.

---

# Reproducibility

## Generate certificates

```bash
openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 1 -nodes
```

---

## Start TLS 1.3 server

```bash
openssl s_server -accept 4433 -cert cert.pem -key key.pem -tls1_3
```

---

## Start TLS 1.2 server

```bash
openssl s_server -accept 4433 -cert cert.pem -key key.pem -tls1_2
```

---

# Future Work

Possible future extensions include:

- Real network testing
- Simulated latency
- Distributed benchmarking
- CPU utilization analysis
- Concurrent handshake analysis
- Microservice environments

---
