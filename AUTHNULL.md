# What I built at AuthNull

**Role:** Software Engineer · **Company:** [AuthNull](https://authnull.com), an identity security and privileged-access management (PAM) platform

**Stack:** Go · PostgreSQL · Redis · Docker · Linux · nginx · ProxySQL (C++) · C#/.NET on Windows · Guacamole/FreeRDP · Azure

> The source code is proprietary, so this page describes the systems and my part in them. I'm happy to go into any of them in depth in an interview.

AuthNull protects the moments when someone signs in to something sensitive: a server, a domain controller, a database, a VPN. I worked across the whole backend. That covers the main Go platform service, the authentication and decision service, the SSH/RDP access gateway, and the Windows domain-controller sensor. My work there amounts to **1,100+ commits** from design doc through deployment.

---

## 1. Agentless privileged-access gateway (SSH and RDP)

**Problem:** Admins need access to Linux and Windows servers. That access should be approved, time-limited, recorded, and done without anyone ever learning the real password. We also didn't want to install an agent on every server.

**What I built**
- Gateway-side **session brokering** for SSH and RDP (Go, Guacamole/FreeRDP). Includes session recording, time-boxed sessions, and live revocation. A background sweeper ends sessions when their access window closes.
- **Privileged account check-out:** request → approval → time-limited use → **automatic password rotation after use**. It works for both local and Active Directory accounts, which are kept in one store under a single account key.
- **Admin credential rotation** for managed servers. It is a staged job (*stage → set → verify the new credential over WinRM → promote*), so a failed rotation never locks the platform out of a server.
- **Kerberos-only RDP** through the gateway. I built guacd on FreeRDP 3 with MIT Kerberos and fixed realm canonicalization (NetBIOS vs DNS realm). Sessions then work for accounts in AD *Protected Users*, where NTLM is disabled.

**Hard part:** Getting Kerberos working inside a container. The gateway sent the NetBIOS realm, the DC answered with the DNS realm, and MIT krb5 quietly dropped the ticket and fell back to NTLM. I tracked it down by testing each layer separately (DNS/SPN resolution, krb5 config, FreeRDP version). Then I wrote it up as a design for a clean switch-over in production.

## 2. Domain-controller sensor: inline MFA for Windows logons

**Problem:** Add MFA to Active Directory sign-ins (RDP, SMB, network logons) without installing anything on the member servers.

**What I built**
- Parts of a **Windows DC sensor** (C#/.NET plus Go components) that reads security events and intercepts authentication traffic on the DC with **WinDivert/WFP**.
- A **Netlogon (MS-NRPC) interceptor.** It sees the member-to-DC secure-channel handshake, derives the session key, **decrypts sealed `NetrLogonSamLogonEx` calls inline** (AES-CFB8, NDR64 decoding), and extracts the user's identity.
- **Inline enforcement:** the sensor holds the logon request and keeps the TCP connection alive while it sends an MFA push. Approve releases the request to the DC. Deny refuses the logon.
- Fixes for local interactive logons on the DC itself (for example `runas`). Those can't be refused beforehand without an agent, so the sensor now ends them right after logon if the user denies the push.

**Hard part:** Implementing a sealed Microsoft RPC protocol from the spec and checking it against real captured traffic on a lab domain. I had to find a key-derivation detail in the spec and the NDR64 vs NDR20 encoding difference, and I proved the decryption step by step using the RPC sequence numbers.

## 3. MFA for databases at the protocol level

**Problem:** Require approval on the user's phone before a database connection goes through, and never give the user the database password.

**What I built**
- An integration with a **custom ProxySQL fork** (PostgreSQL/MySQL wire protocol). On connect, it calls the auth service, raises an approval request, and blocks the connection until the user approves.
- A **database agent** that creates or rotates database roles when a policy grants access, and keeps the proxy's credentials and the backend's credentials in sync.
- Fixes for production problems on on-prem installs, covering proxy health-check roles, password drift between the proxy and the backend, firewall/NSG paths, and nginx routing.

## 4. Conditional-access policy engine

**Problem:** Customers wanted access policies that behave like Microsoft Entra Conditional Access, applied the same way to every product (AD, RADIUS/VPN, databases, servers).

**What I built**
- A policy evaluation engine in Go. Conditions set the scope, **every matching policy counts**, Block wins, and requirements from different policies add up (MFA, session controls, network or location).
- **Deny by default** across all products, with safe exemptions (machine accounts, `krbtgt`) and a rollout switch for existing customers.
- **Report-only** policies and a **"What If"** tool that explains which policies would apply to a sign-in and why.
- **Just-in-time (JIT) access** requests with approval on the phone and network-condition checks.

## 5. Platform and backend fundamentals

- **REST APIs** in Go for the console and agents: accounts, access requests, policies, gateways, recordings.
- **PostgreSQL**: schema design and 150+ versioned migrations, run on several environments.
- **Background workers and job queues** for rotation, sweeping, sync, and sensor jobs, with claimable jobs so that two jobs can't work on the same target at once.
- **Active Directory sync** and **Group Policy import**, reading GPO-defined local administrators so they can be brought under management.
- **On-prem deployments** with Docker Compose, systemd, and nginx reverse proxying. I debugged installs remotely on customer-style networks.
- **How I work:** a design doc first, failing tests next, then small reviewable PRs, each deployed and checked in a lab (domain controller, member servers, gateway) before it was marked done.

---

[← Back to profile](./README.md)
