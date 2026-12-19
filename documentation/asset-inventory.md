# IT Asset Inventory

## 1. Purpose

This document provides an inventory of the IT assets belonging to BrightTech Solutions.

The purpose is to identify the company's technology resources, understand their importance, assign responsibility and determine how they should be protected.

This inventory will also serve as a reference when conducting security risk assessments, planning maintenance and reviewing access to company resources.

## 2. Company Information

| Item | Details |
|---|---|
| Company | BrightTech Solutions |
| Business Type | Small Business |
| Number of Employees | 20 |
| Departments | Management, Finance, HR, IT and Operations |
| IT Environment | Windows, Linux and Cloud Infrastructure |

## 3. Hardware Inventory

The following table contains the planned hardware assets.

| Asset ID | Asset Name | Category | Quantity | Purpose |
|---|---|---|---:|---|
| HW-001 | Windows Server | Server | 1 | Active Directory, DNS, DHCP and file sharing |
| HW-002 | Linux Server | Server | 1 | Linux administration and web services |
| HW-003 | Employee Workstations | Computer | 20 | Daily employee activities |
| HW-004 | IT Administrator Workstation | Computer | 1 | IT administration and maintenance |
| HW-005 | Router / Firewall | Network Device | 1 | Network connectivity and traffic control |
| HW-006 | Network Switch | Network Device | 1 | Connect servers and workstations |
| HW-007 | Backup Storage | Storage | 1 | Store backup copies of important data |

*Note: These are planned lab assets. Actual quantities and specifications will be recorded when the environment is implemented.*

## 4. Software Inventory

| Asset ID | Software | Purpose | Planned Deployment |
|---|---|---|---|
| SW-001 | Windows Server 2022 | Central server administration | Windows Server VM |
| SW-002 | Windows 10/11 | Employee workstation operating system | Client VMs |
| SW-003 | Ubuntu Server | Linux server administration | Linux VM |
| SW-004 | Windows Defender | Endpoint protection | Windows systems |
| SW-005 | Windows Firewall | Host-based network protection | Windows systems |
| SW-006 | Nginx | Web server | Linux Server |
| SW-007 | PowerShell | Windows administration and automation | Administrator workstation / server |
| SW-008 | VirtualBox | Virtual machine management | Lab host PC |

## 5. Network Asset Inventory

| Asset ID | Asset | IP Address | Purpose |
|---|---|---|---|
| NW-001 | Router / Gateway | 192.168.10.1 | Default network gateway |
| NW-002 | Windows Server | 192.168.10.10 | Domain and network services |
| NW-003 | Linux Server | 192.168.10.20 | Linux services |
| NW-004 | Backup Storage | 192.168.10.30 | Backup storage |
| NW-005 | Employee Workstations | DHCP | Employee network access |

**Network:** 192.168.10.0/24

These are proposed lab addresses and will be confirmed during implementation.

## 6. Information Assets

Information assets are important because they contain business information that must be protected against unauthorised access, modification, loss or disclosure.

| Asset ID | Information Asset | Description | Importance |
|---|---|---|---|
| IA-001 | Employee Records | Employee personal and employment information | High |
| IA-002 | Financial Records | Invoices, payroll and financial documents | High |
| IA-003 | Management Documents | Internal reports and business decisions | High |
| IA-004 | Department Files | Documents used by different departments | Medium |
| IA-005 | IT Documentation | Network configurations, procedures and support records | Medium |
| IA-006 | System Backups | Copies of important company data and configurations | High |

## 7. Asset Ownership and Responsibility

Each asset should have an assigned owner or responsible department.

| Asset | Responsible Person / Department |
|---|---|
| Windows Server | IT Department |
| Linux Server | IT Department |
| Employee Workstations | Respective Employees / IT Department |
| Network Equipment | IT Department |
| Financial Records | Finance Department |
| Employee Records | Human Resources |
| Management Documents | Management |
| System Backups | IT Department |

The IT Department is responsible for maintaining the technical inventory and ensuring that assets are properly configured and protected.

## 8. Asset Management Requirements

The following activities will be used to manage company assets:

- Record new hardware and software when introduced.
- Assign responsibility for company equipment.
- Track operating systems and software versions.
- Apply security updates and patches.
- Review user access to information assets.
- Maintain backups of important company data.
- Record asset changes, replacements and disposal.
- Remove access when employees leave the company.
- Review the inventory periodically to keep it accurate.

## 9. Review and Maintenance

The asset inventory should be reviewed periodically and whenever significant changes occur in the company's IT environment.

The IT Department will be responsible for updating the inventory when assets are added, modified, transferred or removed.

| Review Item | Frequency |
|---|---|
| Hardware inventory | Quarterly |
| Software inventory | Quarterly |
| User and asset ownership | Quarterly |
| Network asset information | After significant changes |
| Information asset classification | Annually or after major changes |

## 10. Project Status

**Current status:** Initial asset inventory prepared.

The inventory currently represents the planned BrightTech Solutions lab environment. Actual configurations, asset details and deployment information will be added as the project progresses.
