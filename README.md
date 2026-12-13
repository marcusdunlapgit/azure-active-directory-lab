# Azure Active Directory Lab: Domain Controller + Domain-Joined Client

I built a small Windows domain in Microsoft Azure. One server runs Active Directory, and one Windows 11 PC joins that domain. Then I created users, gave out admin rights, and proved a domain user can log in to the client.

## Goal
- Deploy a Domain Controller (DC-1) and a client PC (Client-1) in Azure on the same virtual network
- Install Active Directory Domain Services and create the domain `mydomain.com`
- Organize accounts with OUs, create an admin, join the client to the domain, and bulk-create users with PowerShell

## Tools and setup
| Item | Detail |
|---|---|
| Cloud | Microsoft Azure (free trial) |
| Region | North Central US |
| Resource group | Active-Directory-RG |
| Virtual network | Active-Directory-VNET (default subnet 10.0.0.0/24) |
| DC-1 | Windows Server 2022 Datacenter: Azure Edition, Standard_B2als_v2, static private IP 10.0.0.4 |
| Client-1 | Windows 11 Pro, same VNet and subnet |
| Domain | mydomain.com (new forest) |

## Part 1: Build the environment

**1. Virtual network created**
![VNet deployed](screenshots/01-vnet-deployed.png)

**2. DC-1 deployed**
![DC-1 deployed](screenshots/02-dc1-deployed.png)

**3. Client-1 deployed on the same network**
![Client-1 deployed](screenshots/03-client1-deployed.png)

**4. DC-1's private IP set to Static (10.0.0.4)**
A domain controller's address can't change, because every client finds the domain through it.
![Static IP](screenshots/04-dc1-static-private-ip.png)

**5. Client-1 DNS pointed to DC-1 (10.0.0.4)**
Client-1 has to use DC-1 as its DNS server, or it can't find `mydomain.com` to join it.

## Part 2: Configure Active Directory

**6. Active Directory Domain Services role installed on DC-1**
![AD DS installed](screenshots/05-adds-role-installed.png)

**7. DC-1 promoted to a domain controller** with a new forest, `mydomain.com`.

**8. Organizational Units (OUs) created:** `_EMPLOYEES`, `_ADMINS`, `_CLIENTS`

**9. Admin account created:** `jane_admin`, added to **Domain Admins**, verified with `whoami`
![jane_admin whoami](screenshots/06-jane-admin-whoami.png)

**10. Client-1 joined to mydomain.com** and moved into the `_CLIENTS` OU
![Client-1 joined domain](screenshots/07-client1-joined-domain.png)

**11. Remote Desktop access:** added **Domain Users** to Remote Desktop Users on **Client-1 only**. I left it off DC-1 on purpose, so regular users can't log in to the domain controller (least privilege).

**12. Bulk users with PowerShell:** a script created `user1` through `user10` in `_EMPLOYEES`.

## Proof
A brand-new domain user logged in to Client-1:
![user1 whoami](screenshots/08-user1-whoami-client1.png)

`whoami` returns `mydomain\user1`, so the login was checked by the domain controller, not the local PC.

## Problems I solved
- **East US 2 had no VM sizes available on the free trial.** I deleted that network and rebuilt everything in North Central US with Standard_B2als_v2.
- **Hybrid Benefit license box was checked by default.** I unchecked it because I don't own a Windows Server license.

## What I learned
- Why a domain controller needs a static IP, and why clients must use it for DNS
- The difference between a forest, a domain, and an OU
- How to give admin rights through group membership (Domain Admins) instead of per-user settings
- How to limit Remote Desktop access to the right machines
- How to create many users at once with PowerShell
- Cost control: stop VMs when not in use, and never upgrade the free trial by accident
