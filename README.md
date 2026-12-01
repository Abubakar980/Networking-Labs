# Production Infrastructure & DevOps Labs

A collection of hands-on Linux and production infrastructure labs built from scratch on local virtual machines—covering networking, service configuration, live failure testing, and troubleshooting notes.

## Lab Environment
* **Host Machine:** Windows 11 (64-bit)
* **Hypervisor:** Oracle VirtualBox
* **Guest OS:** Ubuntu 26.04 LTS Server
* **Networking:** Dual-NIC setup — NAT (`enp0s3`) for outbound updates + Host-Only (`enp0s8`) for SSH and local traffic
* **Access:** OpenSSH via Windows PowerShell

## Labs
* **[Lab 01 — Nginx Reverse Proxy, Load Balancing & Failover](./lab-01-nginx-reverse-proxy/):** Dual-NIC Ubuntu Server setup, OpenSSH, Nginx reverse proxy with Round-Robin load balancing, passive health checks (`max_fails`, `fail_timeout`), live failover testing, and sticky sessions (`ip_hash`).

## Repository Structure
```text
production-infra-labs/
├── README.md
└── lab-01-nginx-reverse-proxy/
    ├── README.md
    ├── reverse-proxy.conf
    └── screenshots/
