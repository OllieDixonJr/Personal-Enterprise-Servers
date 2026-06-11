# Personal Enterprise Lab

**A production grade, self hosted Kubernetes platform running on bare metal, serving the public internet with zero open ports.**

This is not a hobby rack. It runs real workloads for real users: an isolated Kubernetes cluster anyone can provision from their browser, a self hosted AI assistant, and the DevSecOps tooling that keeps it all hardened and compliant. The same patterns I apply to enterprise infrastructure, owned end to end, on hardware I can put my hands on.

![The Personal Enterprise Lab server rack](assets/Personal-Enterprise-Servers.jpg)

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
| Control / platform node | k3s server, ingress, SSO, provisioning | 24 cores | 141 GB | 4 TB | bare metal, always on |
| GPU node ("Cookie") | Self hosted AI inference | 24 cores | 141 GB | 4 TB | RTX 5070, off cluster |

Specs are per server.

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
| Operating system | Linux, bare metal |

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
