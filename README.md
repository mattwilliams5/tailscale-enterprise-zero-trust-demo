# Enterprise Zero Trust Access Demo with Tailscale

## Overview

This project demonstrates how Tailscale can replace traditional VPNs and bastion hosts by providing secure identity-based access to enterprise infrastructure.

The environment simulates a retailer operating workloads in AWS with separate developer, platform engineering, and security teams.

## Business Problem

Organizations often rely on:

- VPN concentrators
- Bastion hosts
- Public SSH
- Firewall exceptions

These solutions increase operational complexity and security risk.

This project demonstrates how Tailscale simplifies secure access using:

- Identity-based networking
- MagicDNS
- Tailscale SSH
- ACL policies

## Architecture

(architecture diagram)

## Components

- Developer Workstation
- Internal Application Server
- Shared Services Server
- HashiCorp Vault
- Tailscale Tailnet

## Validation

- SSH access
- Internal application access
- Vault access
- ACL enforcement

## Future Improvements

- Kubernetes
- CI/CD integration
- Funnel
- Device posture checks