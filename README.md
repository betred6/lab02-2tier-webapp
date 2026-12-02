# Lab 02 — Building a Secure 2-Tier Web Application on Azure

## 🎬 Watch Me Build This Lab!

Walkthrough video coming soon — recorded live, building the lab from scratch.

## Overview

In this lab I built a classic IaaS 2-tier architecture in Azure: a Virtual Network with two subnets — a public subnet for a web server and a private subnet for a database server. The database server has no public IP and is protected by a Network Security Group (NSG) rule that only allows traffic from the web subnet. The internet can reach the web server; only the web server can reach the database server.

## Architecture

```
                 Internet
                    |
              [ snet-web ]          10.1.0.0/24
              vm-web-01             public IP + private 10.1.0.4
                    |
              [ snet-db ]           10.1.2.0/24
              vm-db-01              NO public IP, private 10.1.2.4
```

## What I Built

- **Resource group:** `RG-LAB02-betre` (East US) — a dedicated group so cleanup is one delete
- **Virtual Network:** `vnet-lab2` — address space `10.1.0.0/16`
- **Subnet 1 (public):** `snet-web` — `10.1.0.0/24`
- **Subnet 2 (private):** `snet-db` — `10.1.2.0/24`
- **Web VM:** `vm-web-01` — Ubuntu 24.04 LTS, Standard_D2alds_v6, public IP attached, private IP `10.1.0.4`, SSH key `key-lab02`
- **Database VM:** `vm-db-01` — Ubuntu 24.04 LTS, Standard_D2als_v7, **no public IP**, private IP `10.1.2.4`
- **NSG rule:** `AllowWeb` on `vm-db-01-nsg` — priority 100, Allow, source `10.1.1.0/24`, any port/protocol

## Steps

1. Created the resource group `RG-LAB02-betre` and the Virtual Network `vnet-lab2` (`10.1.0.0/16`) with two subnets: `snet-web` (`10.1.0.0/24`) and `snet-db` (`10.1.2.0/24`).
2. Deployed `vm-web-01` (Ubuntu 24.04, Standard_D2alds_v6) into `snet-web` with a public IP and inbound HTTP (80) + SSH (22), using SSH key `key-lab02`.
3. Deployed `vm-db-01` (Ubuntu 24.04, Standard_D2als_v7) into `snet-db` with **no public IP** — a private server the internet cannot reach directly.
4. Validated connectivity: SSH'd into `vm-web-01` and pinged the database server's private IP `10.1.2.4` — 7 packets sent, 7 received, 0% packet loss. The two tiers talk inside the VNet.
5. Added the NSG inbound rule `AllowWeb` (priority 100) on `vm-db-01-nsg` to explicitly allow traffic from the web tier.

## Screenshots

### 1. Resource group
![Resource group](screenshots/01-resource-group.png)

### 2. Virtual Network subnets
![VNet subnets](screenshots/02-vnet-subnets.png)

### 3. Web server (vm-web-01) — public IP, snet-web
![vm-web-01 overview](screenshots/03-vm-web-overview.png)

### 4. Database server (vm-db-01) — no public IP, snet-db
![vm-db-01 overview](screenshots/04-vm-db-overview.png)

### 5. NSG rules on vm-db-01
![NSG rules](screenshots/05-nsg-rules.png)

### 6. Ping test — web server to database server
![Ping test](screenshots/06-ping-test.png)

## Key Takeaway

Network segmentation is the first line of defense: the database tier never touches the internet. By placing the DB server in a private subnet with no public IP and locking its NSG down to the web subnet, the only path to the data is through the web tier — exactly how production 2-tier (and 3-tier) architectures are built. This lab reinforced my understanding of VNets, subnets, NSGs, and private vs public IP addressing in Azure.

## Cleanup

Delete the resource group `RG-LAB02-betre` to remove all resources created in this lab.
