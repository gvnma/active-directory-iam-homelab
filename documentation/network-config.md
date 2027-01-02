# Network Configuration

## Network Overview

The lab environment uses a virtual network to connect the Windows Server, Windows workstation, Ubuntu Server, and Kali Linux virtual machines. 

The network is designed to simulate a small enterprise environment where centralized identity management, workstation communication, security testing, and log collection can take place.

DC01 serves as the primary domain controller and DNS server for the Active Directory domain. CLIENT01 is joined to the domain and communicates with DC01 for domain authentication and DNS resolution.

The Splunk Server receives Windows security events forwarded by CLIENT01 through Splunk Universal Forwarder. Kali Linux is used to perform controlled security testing against the lab environment.

| VM | Operating System | Role |
|---|---|---|
| DC01 | Windows Server 2022 | Domain Controller |
| CLIENT01 | Windows 11 | Workstation |
| Splunk Server | Ubuntu Server | SIEM |
| Kali | Kali Linux | Security Testing |
