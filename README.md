# Small Business IT Infrastructure and Security Lab

## 1. Project Overview

This project is a practical simulation of how IT infrastructure is managed and secured in a small business environment.

The goal is to build and manage a company IT environment using Windows Server, Linux, networking, user management, endpoint security, backups and troubleshooting.

I'll be taking the role of a System Administrator responsible for maintaining the company's IT systems, managing employee access, securing servers and workstations, and resolving technical issues.

The project uses a fictional company called **BrightTech Solutions**, with 20 employees across different departments.

## 2. Business Scenario

BrightTech Solutions is a small company with 20 employees. Each department uses computers and shared company resources to carry out daily activities.

The company needs a reliable IT environment where:

- Employees have individual accounts instead of sharing login details.
- Access to files and resources is controlled by department.
- Computers receive the correct network settings.
- Servers and workstations are properly configured and maintained.
- Security updates and endpoint protection are in place.
- Important company data is backed up.
- IT problems can be investigated and resolved properly.

My responsibility is to design, configure, maintain and secure this environment.

## 3. Technologies and Tools

The following technologies are planned for this project:

| Technology | Purpose |
|---|---|
| Windows Server | Central user and computer management |
| Active Directory | Employee accounts, groups and authentication |
| Group Policy | Apply security settings and restrictions |
| DNS | Name resolution within the network |
| DHCP | Automatic IP address assignment |
| Ubuntu Server | Linux server administration |
| Nginx | Web server management |
| Windows Defender | Endpoint protection |
| Windows Firewall | Network and connection control |
| PowerShell | Windows administration and automation |
| Linux CLI | Linux system administration |
| Virtualization software | Build and manage the lab environment |

The exact tools and versions will be documented as the project develops.

## 4. Company Structure

The fictional company has five departments:

| Department | Employees |
|---|---:|
| Management | 3 |
| Finance | 4 |
| Human Resources | 3 |
| IT | 4 |
| Operations | 6 |
| **Total** | **20** |

Each employee will have an individual user account. Department-based groups will be used to manage access to shared resources.

## 5. Network Design

The lab will use a private network with the following proposed IP addressing plan.

| Device | IP Address |
|---|---|
| Router / Gateway | `192.168.10.1` |
| Windows Server | `192.168.10.10` |
| Linux Server | `192.168.10.20` |
| Backup Storage | `192.168.10.30` |
| Employee Workstations | Assigned through DHCP |
| Network | `192.168.10.0/24` |

The Windows Server will initially handle Active Directory, DNS, DHCP and file sharing. The Linux Server will be used for Linux administration and web services.

This is a simplified lab design. The final configuration may change as the environment develops.

## 6. Planned Infrastructure

The environment will contain:

- A router or firewall to control network traffic.
- A network switch connecting servers and workstations.
- A Windows Server for central user and computer management.
- A Linux Server for Linux administration and web services.
- Employee workstations for testing domain access and security policies.
- Backup storage for protecting important data.

## Network Architecture

```mermaid
flowchart TB
    Internet((Internet))
    FW[Router / Firewall]
    SW[Network Switch]

    Internet --> FW
    FW --> SW

    SW --> WS[Windows Server]
    SW --> PC1[Employee Workstation]
    SW --> LS[Linux Server]
    SW --> BK[Backup Storage]

    WS --> AD[Active Directory]
    WS --> DNS[DNS and DHCP]
    WS --> FILE[File Sharing and Group Policy]
```

## 7. Project Implementation

The project will be completed in stages.

### Phase 1: Infrastructure Planning
- Define the company structure and departments.
- Identify the required servers and workstations.
- Plan the network and IP addressing.
- Identify user access and security requirements.

### Phase 2: Windows Server Administration
- Install and configure Windows Server.
- Set up Active Directory Domain Services.
- Create the company domain.
- Create employee accounts and department groups.
- Configure DNS and DHCP.
- Configure Group Policy.

### Phase 3: Workstation Management
- Connect Windows workstations to the domain.
- Test employee authentication.
- Apply Group Policy settings.
- Configure user and folder permissions.
- Troubleshoot login and access problems.

### Phase 4: Linux Server Administration
- Install and configure Ubuntu Server.
- Create users and groups.
- Configure file permissions.
- Secure SSH access.
- Install and configure Nginx.
- Monitor services and system logs.

### Phase 5: Security and Maintenance
- Configure Windows Defender and firewall settings.
- Review user permissions and access rights.
- Apply system updates and security patches.
- Monitor system logs.
- Configure backups and test data recovery.

### Phase 6: IT Support and Troubleshooting
- Simulate common employee IT issues.
- Investigate network connectivity problems.
- Troubleshoot login and file access issues.
- Investigate server and service failures.
- Document incidents, findings and resolutions.

## 8. Documentation and Evidence

Each phase will be documented with:

- Configuration steps.
- Commands and explanations.
- Screenshots of important settings and results.
- Problems encountered and how they were resolved.
- Security considerations.
- Lessons learned.

Screenshots and supporting evidence will be organised in a separate folder within this repository.

## 9. Project Status

**Current stage:** Infrastructure planning.

| Project Area | Status |
|---|---|
| Company and department planning | In progress |
| Network design | Planned |
| Windows Server and Active Directory | Not started |
| Workstation management | Not started |
| Linux Server administration | Not started |
| Security configuration | Not started |
| Backup and recovery | Not started |
| IT support simulations | Not started |

## 10. Project Outcome

By completing this project, I aim to gain practical experience in managing a small business IT environment.

The project will demonstrate my ability to:

- Manage users, groups and access permissions.
- Configure and maintain Windows and Linux servers.
- Manage basic network services.
- Secure workstations and servers.
- Perform system maintenance and backups.
- Troubleshoot technical issues.
- Document IT configurations and support activities.

This is an ongoing hands-on project. The repository will be updated as each phase is completed.
