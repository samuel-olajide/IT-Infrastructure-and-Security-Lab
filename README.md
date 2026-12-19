# Small Business IT Infrastructure, Security and GRC Lab

## 1. Project Overview

This project is a practical simulation of how IT infrastructure is managed, maintained and secured in a small business environment.

The project focuses on System Administration, IT Support, Cybersecurity and Governance, Risk and Compliance (GRC).

I'll be taking the role of a System Administrator responsible for managing the company's IT infrastructure, employee accounts, servers, network services, security and technical support.

The project uses a fictional company called **BrightTech Solutions**, with 20 employees across five departments.

The goal is to build a working IT environment, identify common security risks, apply appropriate controls and document how the environment is managed.

## 2. Business Scenario

BrightTech Solutions is a small company with 20 employees. Each department uses computers and shared company resources to carry out daily activities.

The company needs a reliable IT environment where:

- Employees have individual accounts with appropriate access permissions.
- Access to company files and resources is controlled by department.
- Computers and servers are properly configured and maintained.
- Network services are available and managed centrally.
- Security updates and endpoint protection are in place.
- Important company data is backed up.
- Security risks are identified and addressed.
- IT problems and security incidents are properly investigated and documented.
- Company IT policies and procedures are followed.

My responsibility is to design, configure, maintain and secure this environment.

## 3. Technologies and Tools

The following technologies and tools are planned for the project.

| Technology / Tool | Purpose |
|---|---|
| Windows Server 2022 | Central user and computer management |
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
| Microsoft Azure | Cloud infrastructure and administration |
| VirtualBox | Build and manage virtual machines |
| GitHub | Project documentation and version control |
| Cisco Packet Tracer	| Network design, VLANs, routing and network simulation |
| VirtualBox	| Virtual machine management |

The exact tools and versions used will be documented as the project develops.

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

Each employee will have an individual user account. Department-based security groups will be used to manage access to shared resources.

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

### Network Architecture

The diagram below shows the planned network structure for BrightTech Solutions.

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

    PC1 --> EP[Endpoint Protection]
    LS --> SSH[SSH and Nginx]
    BK --> REC[Backup and Recovery]
```

## 6. Project Scope

The project will cover four main areas.

### A. System Administration

- Windows Server installation and configuration.
- Active Directory and domain management.
- Employee account and group management.
- Group Policy configuration.
- DNS and DHCP administration.
- File sharing and access permissions.
- Linux user and permission management.
- Server maintenance and monitoring.
- System updates and patch management.

### B. IT Support

- Employee workstation configuration.
- User account and login troubleshooting.
- Network connectivity troubleshooting.
- DNS and DHCP troubleshooting.
- File and folder access issues.
- Server and application troubleshooting.
- IT support ticket documentation.
- Incident investigation and resolution.

### C. Cybersecurity

- Endpoint protection configuration.
- Windows Firewall configuration.
- Secure remote access.
- User access reviews.
- Security patch management.
- System log monitoring.
- Identification of suspicious activities.
- Backup and recovery testing.
- Basic incident response.

### D. Governance, Risk and Compliance (GRC)

GRC will support the technical activities by providing documentation, accountability and risk management.

Activities will include:

- IT asset inventory.
- Identification and assessment of security risks.
- User access control policies.
- Password and acceptable-use policies.
- Backup and recovery policies.
- Security incident reporting procedures.
- Access reviews and account management records.
- Security control documentation.
- Basic compliance reviews against selected security frameworks.

## 7. GRC Frameworks and References

The project will use selected guidance from the following frameworks:

| Framework | Application in the Project |
|---|---|
| ISO/IEC 27001 | Information security management, risk assessment and security controls |
| NIST Cybersecurity Framework | Identify, Protect, Detect, Respond and Recover |
| CIS Controls | Practical security recommendations and system protection |

These frameworks will be used as references when designing and reviewing security controls.

Referencing these frameworks does not mean the fictional company is certified or formally compliant with them. The project will document the controls implemented and the evidence collected.

## 8. Project Implementation

The project will be completed in stages.

### Phase 1: Business and Infrastructure Planning

- Define the company structure and departments.
- Identify company assets and IT resources.
- Prepare the network architecture and IP addressing plan.
- Identify business and security requirements.
- Conduct an initial security risk assessment.

### Phase 2: Windows Server Administration

- Install and configure Windows Server.
- Set up Active Directory Domain Services.
- Create the company domain.
- Create employee accounts and department groups.
- Configure DNS and DHCP.
- Configure Group Policy.
- Set up file sharing and access permissions.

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

### Phase 5: Cybersecurity and System Maintenance

- Configure Windows Defender and firewall settings.
- Review user permissions and access rights.
- Apply system updates and security patches.
- Monitor system logs.
- Investigate suspicious activities.
- Configure and test backups.

### Phase 6: Backup and Recovery

- Define backup requirements.
- Configure server and data backups.
- Schedule backup tasks.
- Perform recovery tests.
- Document backup results and recovery procedures.

### Phase 7: Governance, Risk and Compliance

- Maintain an IT asset inventory.
- Prepare and maintain a risk register.
- Document access control and security policies.
- Define account onboarding and offboarding procedures.
- Document incident response procedures.
- Review implemented security controls.
- Maintain evidence of important security activities.

### Phase 8: IT Support and Troubleshooting

- Simulate common employee IT issues.
- Investigate network connectivity problems.
- Troubleshoot login and file access issues.
- Investigate server and service failures.
- Handle basic security incidents.
- Document incidents, findings and resolutions.

## 9. Documentation and Evidence

Each phase will be documented with:

- Configuration steps and explanations.
- Commands used and their purpose.
- Screenshots of important settings and results.
- Problems encountered and how they were resolved.
- Security considerations.
- Relevant policies and procedures.
- Testing results and lessons learned.

Screenshots, reports and supporting evidence will be organised in separate folders within this repository.

## 10. Project Status

**Current stage:** Business and infrastructure planning.

| Project Area | Status |
|---|---|
| Company and department planning | Completed |
| Conceptual network architecture | Completed |
| Active Directory design | In progress |
| Asset inventory | Not started |
| Initial risk assessment | Not started |
| Windows Server and Active Directory | Not started |
| Workstation management | Not started |
| Linux Server administration | Not started |
| Cybersecurity configuration | Not started |
| Backup and recovery | Not started |
| GRC documentation and control reviews | Not started |
| IT support simulations | Not started |

## 11. Expected Project Outcomes

By completing this project, I aim to gain practical experience in managing and securing a small business IT environment.

The project will demonstrate my ability to:

- Manage users, groups and access permissions.
- Configure and maintain Windows and Linux servers.
- Manage basic network services.
- Secure workstations and servers.
- Perform system maintenance and backups.
- Identify and assess common IT security risks.
- Apply security controls and document their effectiveness.
- Troubleshoot technical issues.
- Investigate and document security incidents.
- Maintain IT policies, procedures and technical records.

This is an ongoing hands-on project. The repository will be updated as each phase is completed, including configuration details, testing results, challenges and supporting evidence.
