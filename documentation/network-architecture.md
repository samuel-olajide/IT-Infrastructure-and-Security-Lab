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
