# Hi, I'm Satyam Gupta 👋

**Software Engineer, backend and systems.** I write Go services that sit in the authentication path. They speak network protocols, run on Linux, and enforce access in real time.

At **[AuthNull](https://authnull.com)** I build a privileged-access and identity-security platform: SSH/RDP access gateways, MFA for Active Directory and databases, credential vaulting and rotation, and policy engines.

📄 **[Read what I've built at AuthNull →](./AUTHNULL.md)**

---

### What I work on

- **Backend services in Go:** REST APIs, background job workers, policy engines, PostgreSQL schema and migrations, Redis
- **Networking and protocols:** SSH, RDP, Kerberos, NTLM, MS-NRPC (Netlogon), the PostgreSQL wire protocol, RADIUS, plus packet capture and inline interception on Windows (WinDivert/WFP)
- **Linux and infrastructure:** Docker / Docker Compose, systemd, nginx, ProxySQL, on-prem and cloud (Azure) deployments, CI/CD
- **Security engineering:** MFA, conditional access, just-in-time access, credential rotation, session recording, Active Directory

### Tech

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![nginx](https://img.shields.io/badge/nginx-009639?logo=nginx&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

### Highlights

- 🔐 Built an **agentless privileged-access gateway** for SSH and RDP. It brokers sessions, records them, and checks out vaulted credentials, with Kerberos-only RDP that works even for accounts in AD *Protected Users*.
- 🛰️ Built a **domain-controller sensor** that intercepts and decrypts sealed Netlogon traffic inline. It holds a logon until the user approves an MFA push, then releases it or refuses it.
- 🗄️ Built **MFA for database access** at the wire-protocol level, through a ProxySQL fork. Also built a database agent that rotates credentials when a policy grants access.
- ⚖️ Built a **conditional-access policy engine** modelled on Microsoft Entra: deny by default, the most restrictive policy wins, report-only mode, and a "What If" check.
- 📈 **1,100+ commits** across the platform's Go backend, auth service, access gateway, and AD sensor, from design docs to production.

### Projects

<!-- Pin your public repos on your profile, and add one line for each here. -->
| Project | What it is |
|---|---|
| [**kvmctl**](https://github.com/Satyam1023/kvmctl) | REST API in Go for KVM virtual machines via libvirt (pure-Go RPC, no cgo): cloud-init provisioning, qcow2 overlays, snapshots, all-or-nothing create with rollback, integration-tested against real libvirtd |

---

📫 **Contact:** [LinkedIn](https://www.linkedin.com/in/satyamgupta20/) · [guptasatyam1023@gmail.com](mailto:guptasatyam1023@gmail.com) · Bengaluru, India
