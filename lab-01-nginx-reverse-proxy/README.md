# Lab 01: Nginx Reverse Proxy, Load Balancing & Zero-Downtime Failover

Built a local production-style reverse proxy and load-balancing environment on Ubuntu Server 26.04 LTS to test traffic distribution, passive health checks, automatic failover, and sticky sessions.

## Architecture

```text
Windows 11 Host (192.168.56.1)
        │  HTTP (Port 80) via Host-Only Network
        ▼
┌───────────────────────────────────────────┐
│  Ubuntu 26.04 LTS VM (192.168.56.101)     │
│                                           │
│   ┌───────────────────────────────────┐   │
│   │  Nginx Reverse Proxy (:80)        │   │
│   │  - Round-Robin / ip_hash          │   │
│   │  - max_fails=2, fail_timeout=10s  │   │
│   └──────────┬──────────────┬─────────┘   │
│              │              │             │
│              ▼              ▼             │
│   ┌────────────────┐ ┌────────────────┐   │
│   │ Backend 1      │ │ Backend 2      │   │
│   │ 127.0.0.1:8081 │ │ 127.0.0.1:8082 │   │
│   └────────────────┘ └────────────────┘   │
└───────────────────────────────────────────┘
