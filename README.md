
---

# DNS Architecture on Linux with AdGuard, systemd-resolved, Docker, and Tailscale

This document describes a **clean and intentional DNS architecture** on a Linux system using:

* **AdGuard Home** (running in Docker)
* **systemd-resolved**
* **Tailscale**
* **Docker networking**
* **Modern browsers (Firefox/Chromium)**

The focus is on **clear separation of responsibilities** and a **top-to-down mental model**.

---

## 1. High-Level Overview

DNS resolution is not handled by a single component.
It is a **layered system**, where each layer has a clearly defined role.

```
Application
   ↓
/etc/resolv.conf
   ↓
systemd-resolved
   ↓
AdGuard Home
   ↓
Upstream DNS
```

---

## 2. Applications

Applications (browsers, CLI tools, system services):

* Do not perform DNS resolution themselves
* Read `/etc/resolv.conf` to determine where DNS queries should be sent

### Browser behavior

Modern browsers may support DNS-over-HTTPS (DoH).
When disabled, browsers use the system resolver and follow the same DNS path as all other applications.

---

## 3. `/etc/resolv.conf`

`/etc/resolv.conf` acts as a **DNS direction file**:

* It does not resolve DNS
* It only specifies the resolver endpoint

This file may be managed dynamically by networking or VPN software.
Dynamic management allows multiple DNS sources (local network, VPNs) to coexist cleanly.

---

## 4. systemd-resolved

`systemd-resolved` functions as the **DNS policy and routing engine**.

Its responsibilities include:

* Selecting DNS servers per network interface
* Merging DNS information from:

  * Local networks
  * VPNs (such as Tailscale)
* Handling local name resolution protocols (mDNS, LLMNR)

`systemd-resolved` determines **where DNS queries are sent**, not how they are filtered.

---

## 5. AdGuard Home

AdGuard Home operates as the **primary DNS server**.

Responsibilities:

* Listening for DNS queries on port 53
* Filtering domains (ads, trackers, unwanted content)
* Logging DNS requests
* Forwarding allowed queries to upstream DNS servers

AdGuard is the **only component** responsible for answering DNS queries.

---

## 6. Upstream DNS

Upstream DNS servers provide authoritative responses for allowed queries.

Examples include:

* Public DNS providers
* ISP DNS servers
* Private enterprise resolvers

Applications never communicate with upstream DNS directly — all traffic flows through AdGuard.

---

## 7. Docker Networking

Docker manages its own networking stack:

* Bridge interfaces (`docker0`, `br-*`)
* Virtual Ethernet pairs (`veth*`)

These interfaces are **internal to Docker** and are unrelated to system DNS resolution.

---

## 8. Tailscale Integration

Tailscale integrates at the DNS routing layer:

* Injects DNS configuration into `systemd-resolved`
* Does not act as a DNS server itself
* Allows DNS rules to apply consistently across VPN and local traffic

This ensures DNS behavior remains uniform regardless of network location.

---

## 9. Separation of Responsibilities

| Component          | Responsibility               |
| ------------------ | ---------------------------- |
| Applications       | Request DNS resolution       |
| `/etc/resolv.conf` | Direct DNS traffic           |
| systemd-resolved   | DNS routing and policy       |
| AdGuard Home       | DNS resolution and filtering |
| Upstream DNS       | Authoritative answers        |
| Docker             | Container networking         |
| Tailscale          | VPN and DNS injection        |



## 10. Resulting Architecture

The final system provides:

* A single authoritative DNS server (AdGuard)
* Consistent DNS behavior across networks
* Clean integration with containers and VPNs
* A maintainable and extensible design

---

### Purpose of this Repository

This repository documents the **architecture and reasoning**, not just commands.
Understanding this flow allows the same design to be applied to other Linux systems with minimal changes.

---
