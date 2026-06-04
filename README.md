# Active Directory Home Lab (Windows Server 2022)

## Overview
A hands-on lab simulating enterprise user management in an Active Directory environment. I built a Windows Server domain controller from scratch and configured a domain with organizational units, users, security groups, and Group Policy.

## Environment / Tech Stack
- Windows Server 2022 Standard (Desktop Experience), VirtualBox VM
- Active Directory Domain Services (AD DS) + DNS
- Domain: cesarlab.local

## What I Built
- Installed Windows Server 2022 in a VM and promoted it to a domain controller (new forest)
- Created an organizational unit (OU) structure to mirror company departments (IT, HR, Sales)
- Created and managed user accounts within the OUs
- Created security groups and managed group membership (e.g. HR-Staff)
- Configured and linked a Group Policy Object (GPO) to enforce a password policy

## Screenshots
**1. VM configuration**

![VM config](01-vm-config.png)

**2. Domain controller roles (AD DS + DNS)**

![Server Manager](02-server-manager-roles.png)

**3. Organizational unit structure**

![OU structure](03-ou-structure.png)

**4. User accounts**

![Users](04-users.png)

**5. Security group membership**

![Group members](05-group-members.png)

**6. Group Policy Object linked to OU**

![GPO](06-gpo.png)

## What I Learned
This project taught me how Active Directory organizes and manages users in an enterprise environment. Through this I learned how a domain controller acts as the central authority for a network, how organizational units structure users by department, and how security groups allow managing permissions for multiple users at once instead of one by one. Setting up and linking a Group Policy Object also showed me how administrators enforce rules across an entire domain from one place. The most important piece are the tasks i practiced here, creating accounts, managing group membership, and applying policies - the same things a help desk handles day to day, which gave me hands-on familiarity with some tasks performed by the role.
