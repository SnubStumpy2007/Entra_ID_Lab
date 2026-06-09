# Microsoft Entra ID Lab

## Overview

This repository documents my hands-on learning and lab work with Microsoft Entra ID (formerly Azure Active Directory), Microsoft 365, and hybrid identity environments.

The goal of this project is to develop practical skills relevant to Help Desk, Systems Administration, Identity and Access Management (IAM), and Cybersecurity roles by building and documenting real-world identity management scenarios.

---

## Skills Demonstrated

- Microsoft Entra ID Administration
- Microsoft 365 Administration
- User and Group Management
- Role-Based Access Control (RBAC)
- Multi-Factor Authentication (MFA)
- Conditional Access Policies
- Identity Protection
- Self-Service Password Reset (SSPR)
- Microsoft Graph PowerShell
- Device Registration and Entra Join
- Hybrid Identity
- Entra Connect Sync
- Entra Cloud Sync
- Administrative Units
- Privileged Identity Management (PIM)

---

## Lab Environment

### Cloud Environment

- Microsoft 365 Developer Tenant
- Microsoft Entra ID
- Microsoft 365 Admin Center
- Azure Portal

### On-Premises Environment

- Windows Server 2022
- Windows 11 Client
- Hyper-V Virtualization

### Hybrid Identity Components

- Active Directory Domain Services
- Microsoft Entra Connect Sync
- Microsoft Entra Cloud Sync

---

## Projects

### Identity Management

- Create and manage user accounts
- Bulk user provisioning
- Guest account administration
- User licensing
- Password management

### Group Management

- Security Groups
- Microsoft 365 Groups
- Dynamic Groups

### Role Management

- Global Administrator
- User Administrator
- Helpdesk Administrator
- Custom Azure Roles

### Device Management

- Microsoft Entra Registered Devices
- Microsoft Entra Joined Devices
- Hybrid Joined Devices

### Security Controls

- Multi-Factor Authentication (MFA)
- Conditional Access Policies
- Identity Protection
- Self-Service Password Reset (SSPR)

### Hybrid Identity

- Entra Connect Sync Deployment
- Entra Cloud Sync Deployment
- Synchronization Monitoring
- Synchronization Troubleshooting

### PowerShell & Microsoft Graph

- Graph Module Installation
- Connecting to Microsoft Graph
- User Administration with PowerShell
- Group Administration with PowerShell
- Automation Tasks

---

## Security Scenarios

### Compromised User Account

**Scenario:** A user reports suspicious login activity.

**Response Process:**

1. Review sign-in activity.
2. Investigate suspicious authentication attempts.
3. Force password reset.
4. Revoke active sessions.
5. Enable or verify MFA.
6. Review Conditional Access policies.

---

### Access Review Process

**Scenario:** Review existing access permissions.

**Response Process:**

1. Review group memberships.
2. Validate business need.
3. Remove unnecessary access.
4. Document changes.

---

## Lessons Learned

Through this lab I have learned:

- Identity is the modern security perimeter.
- Least-privilege access reduces risk.
- Conditional Access significantly improves account security.
- MFA dramatically reduces account compromise risk.
- Hybrid identity environments introduce unique synchronization challenges.
- Microsoft Graph is becoming the preferred management interface for Microsoft cloud services.

---

## Future Enhancements

- Automated user provisioning with PowerShell
- Automated reporting with Microsoft Graph
- Advanced Conditional Access configurations
- Privileged Identity Management (PIM) workflows
- Identity Governance and Access Reviews
- Hybrid identity troubleshooting scenarios

---

## Career Relevance

This project supports my development toward roles including:

- IT Support Specialist
- Help Desk Technician
- Systems Administrator
- Identity and Access Management (IAM) Administrator
- Cybersecurity Analyst
- Microsoft 365 Administrator
- USAF Cyber Operations

---

## Certifications and Studies

Current Certifications:

- CompTIA Security+
- CompTIA Network+
- CompTIA A+

Current Studies:

- Cisco CCNA
- Microsoft Entra ID
- Microsoft 365 Administration
- Air Force Officer Qualifying Test (AFOQT)

---

## Author

**Nick Stypinski**

Cybersecurity & Information Assurance Graduate

20 years of customer-facing problem-solving experience combined with formal cybersecurity education, industry certifications, and hands-on IT lab development.

---

## Repository Structure

```
Entra-ID-Lab/
│
├── User-Management/
├── Group-Management/
├── RBAC/
├── MFA/
├── Conditional-Access/
├── Identity-Protection/
├── SSPR/
├── Devices/
├── Entra-Connect/
├── PowerShell/
├── Screenshots/
└── README.md
```

---

## Disclaimer

This repository is intended for educational and portfolio purposes. All users, devices, groups, and environments are lab-created and do not contain production data.
