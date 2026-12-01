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


Environment
Host: Windows 11 + VirtualBox
VM: Ubuntu 26.04.1 LTS Server (2 vCPU, 2 GB RAM)
Networking: Dual-NIC setup — NAT (enp0s3) for internet access + Host-Only (enp0s8, 192.168.56.101) for SSH and HTTP traffic
Backends: Two isolated Python HTTP servers bound locally on ports 8081 and 8082


Nginx Configuration (/etc/nginx/sites-available/reverse-proxy)

upstream backend_pool {
    # Uncomment for sticky sessions:
    # ip_hash;
    server 127.0.0.1:8081 max_fails=2 fail_timeout=10s;
    server 127.0.0.1:8082 max_fails=2 fail_timeout=10s;
}

server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://backend_pool;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}


Verification & Tests Performed
1. Round-Robin Load Balancing
Sent 6 consecutive HTTP requests from the Windows host:
PowerShell
1..6 | ForEach-Object { (Invoke-WebRequest [http://192.168.56.101](http://192.168.56.101) -UseBasicParsing).Content.Trim() }
Result: Traffic alternated cleanly between Backend Server 1 (Port 8081) and Backend Server 2 (Port 8082).

2. Chaos / Failover Test
Simulated an unexpected crash by killing Backend 1 while sending live traffic:
Bash
pkill -f "http.server 8081"
Result: Zero client-side downtime or 502 errors. Nginx logged connect() failed (111: Connection refused) twice (matching max_fails=2), marked 8081 unhealthy for 10 seconds, and routed all requests to 8082.

3. Sticky Sessions (ip_hash)
Brought Backend 1 back online, enabled ip_hash; in the upstream block, and reloaded Nginx.Result: All consecutive requests from the same client IP pinned consistently to a single backend server while both remained healthy.

Real-World Troubleshooting Notes:
Hyper-V / VirtualBox CPU Soft Lockups: Disabled Windows Memory Integrity and hypervisor launch type to switch VirtualBox out of fallback emulation mode.
Post-Install apt CD-ROM Error: Removed stale /etc/apt/sources.list.d/cdrom.sources after detaching the installation ISO so openssh-server and nginx could install cleanly.
Secondary NIC Configuration: Configured Netplan (/etc/netplan/99-hostonly.yaml) to bring up enp0s8 on the Host-Only subnet.
