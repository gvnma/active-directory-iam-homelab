# Lab Architecture

## Overview

This project consists of a virtualized Windows Active Directory environment integrated with a centralized Splunk SIEM server. The lab was designed to simulate a small enterprise network environment, allowing for hands-on experience with identity and access management, Windows administration, security monitoring, and attack detection. The infrastructure consists of multiple virtual machines, each serving a specific role within the environment.

[View Active Directory Project](https://github.com/gvnma/active-directory-iam-homelab/blob/main/documentation/Active%20Directory%20Project.pdf)

DC01: Windows Server 2022 domain controller responsible for Active Directory Domain Services (AD DS), DNS, user management, security groups, and Group Policy.

CLIENT01: Windows 11 workstation joined to the Active Directory domain. Used to simulate an employee workstation and generate Windows security events.

Splunk Server: Linux-based server hosting Splunk Enterprise, responsible for collecting, indexing, and searching security logs.

Kali Linux: Security testing workstation used to simulate authentication attacks and other security testing activities.

Windows Event Logs are forwarded from the Windows environment to the centralized Splunk server using Splunk Universal Forwarder.

The resulting infrastructure provides an environment for monitoring authentication activity, investigating security events, and testing detection capabilities.

## Software Requirements

### Virtualization Software

**Oracle VirtualBox**

Used to create and manage the virtual machines
within the lab environment.

[Download VirtualBox](https://www.virtualbox.org/wiki/Downloads)

### Operating Systems

**Windows Server 2022**

Used for the domain controller (DC01), providing
Active Directory and DNS services.

[Download Windows Server 2022](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022)

**Windows 11**

Used for the domain workstation (CLIENT01).

[Download Windows 11](https://www.microsoft.com/software-download/windows11)

**Ubuntu Server**

Used as the host operating system for the Splunk
Enterprise server, responsible for centralized log
collection, indexing, and security monitoring.

[Download Ubuntu Server](https://ubuntu.com/download/server)

**Kali Linux**

Used as the security testing workstation to perform
penetration testing and simulate authentication attacks
against the lab environment.

[Download Kali Linux](https://www.kali.org/get-kali/)

### Security and Monitoring Tools

**Splunk Enterprise**

Used for centralized log collection, indexing,
and security event monitoring.

[Download Splunk](https://www.splunk.com/en_us/download/splunk-enterprise.html)

**Splunk Universal Forwarder**

Installed on the Windows CLIENT01 VM. Collects Windows Event Logs and forwards them to the Splunk Enterprise server for centralized monitoring.

[Download Splunk Universal Forwarder](https://www.splunk.com/en_us/download/universal-forwarder.html)

**Atomic Red Team**

Used to execute controlled adversary emulation tests to generate security events and evaluate detection capabilities.

[Download Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)

**Crowbar**

Used from the Kali Linux VM to perform remote authentication testing against the lab environment.

[Download Crowbar](https://github.com/galkan/crowbar)

