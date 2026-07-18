# Personal Enterprise Lab

**A production grade, self hosted Kubernetes platform on my own enterprise hardware, serving the public internet with zero open ports.**

This is not a hobby rack. It runs real workloads for real users: an isolated Kubernetes cluster anyone can provision from their browser, a self hosted AI assistant, and the DevSecOps tooling that keeps it all hardened and compliant. The same patterns I apply to enterprise infrastructure, owned end to end, on hardware I can put my hands on.

![The Personal Enterprise Lab rack, three Dell PowerEdge servers, Cisco and Netgear switching, and the RGB GPU workstation](assets/Home-Lab.jpg)

---

## What it is

A single, GitOps driven k3s platform that is public, authenticated, and hardened. Visitors reach it through a Cloudflare Tunnel, so there is **not one inbound port open** on the network. Authentication is handled by Authelia single sign on in front of every service. Once signed in, the platform provisions each user an isolated cluster and dashboard on demand, then tears it down when they are done.

It exists to prove a point: enterprise grade security and platform engineering should be something you can run and inspect, not just read about on a slide.

---

## Architecture

```mermaid
flowchart TD
  user["Visitor browser"] --> cf["Cloudflare DNS and Tunnel<br/>zero inbound ports"]
  cf --> traefik["Traefik ingress"]
  traefik --> authelia["Authelia SSO"]
  authelia --> k3s["k3s platform"]
  k3s --> prov["Per user k3d clusters<br/>and Headlamp dashboards"]
  k3s --> stig["KubeSTIG compliance scans"]
  k3s --> ai["GPU node: Ollama and Open WebUI"]
  git["git push"] --> gitops["GitOps reconciliation"] --> k3s
```

---

## Hardware

| Node | Role | CPU | Memory | Storage | Notes |
|---|---|---|---|---|---|
| Dell PowerEdge 1 | Proxmox VE host, runs the k3s platform VM | 2x Intel Xeon L5640 (12C/24T) | 142 GB | 1.8 TB hardware RAID (PERC H700) | dual socket, always on |
| Dell PowerEdge 2 | Proxmox VE host | 2x Intel Xeon X5570 (8C/16T) | 118 GB | 2x 2 TB mirrored | dual socket |
| Dell PowerEdge 3 | Proxmox VE host | 2x Intel Xeon L5630 (8C/16T) | 47 GB | 2 TB hardware RAID (PERC 6/i) | dual socket, standalone |
| GPU workstation ("Cookie") | Self hosted AI inference | Intel Core i7 14700KF (20C/28T) | 64 GB | 16 TB | GeForce RTX 5070, off cluster |

**Lab totals: 7 CPUs across 6 Xeon sockets plus one desktop chip, 84 logical processors, roughly 370 GB of RAM, and about 22 TB of usable storage (close to 30 TB raw before mirroring).** Every rack drive sits behind RAID mirroring, so a disk failure is an inconvenience rather than a disaster.

The k3s platform itself runs as a Rocky Linux 9 VM (14 vCPU, 64 GB) on the Proxmox cluster.

---

## Platform and tooling

| Layer | Tooling |
|---|---|
| Orchestration | k3s, k3d (per user clusters) |
| Ingress and routing | Traefik |
| Identity and access | Authelia single sign on |
| Public access | Cloudflare DNS and Tunnel (zero open ports, trusted edge cert) |
| Delivery | GitOps reconciliation |
| Dashboards | Headlamp, provisioned per user |
| Self hosted AI | Ollama and Open WebUI, GPU accelerated |
| Compliance | KubeSTIG, DISA Kubernetes STIG scanning to CKL |
| Virtualization | Proxmox VE cluster on Dell PowerEdge |
| Operating system | Rocky Linux, RHEL family |

---

## Security highlights

- **Zero open ports.** The platform is public through a Cloudflare Tunnel. There is no inbound port forwarding and no exposed management plane.
- **Single sign on everywhere.** Authelia gates every service; there is no unauthenticated surface.
- **Per user isolation.** Each visitor gets their own k3d cluster and dashboard, scoped and disposable, with no access to the host or to other users.
- **Compliance as code.** The cluster is scanned against the DISA Kubernetes STIG with [KubeSTIG](https://github.com/OllieDixonJr/kubestig), producing CKL output, the same evidence format used in regulated environments.
- **GitOps driven.** Changes flow through Git, reconciled onto the cluster, so the running state matches the declared state.

---

## What it runs

- **A live, public Kubernetes demo** at [olliedixonjr.com](https://olliedixonjr.com). Sign in and provision a real, isolated cluster and dashboard from your browser.
- **A self hosted AI assistant**, running entirely on local GPU hardware, no third party API.
- **KubeSTIG**, the open source DISA Kubernetes STIG compliance scanner that hardens the platform.

---

## Notes

- This repository documents the architecture and approach. The live deployment manifests are managed via GitLab.

Built and operated by [Ollie Dixon](https://github.com/OllieDixonJr). DevSecOps and Kubernetes Security Specialist.
