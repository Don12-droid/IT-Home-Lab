# IT Home Lab

I built this collection of **15 hands-on labs** while preparing for CompTIA A+. I use a Windows 11 virtual machine and Server Academy simulations to practice diagnosing support issues, managing accounts and verifying fixes.

## Featured labs

- **[14 · Employee onboarding and offboarding](labs/14-active-directory-onboarding-offboarding.md)** — I completed two simulated HR tickets. I created a sales account, verified group memberships and disabled a departing employee’s account while retaining the directory record. Server Academy validated all 10 checks.
- **[15 · Restoring DHCP service](labs/15-windows-dhcp-apipa.md)** — I traced a failed lease request to a disabled DHCP server. After enabling it on the router, I ran `ipconfig /renew` again and verified that PC1 received an address in the configured pool and the correct gateway.

## Lab environment

| Environment | Tools and configuration |
| --- | --- |
| Windows desktop | Windows 11 Pro ARM in UTM, standard and administrator accounts, PowerShell, Task Manager and Device Manager |
| Windows Server simulation | Active Directory Domain Services (AD DS) and Active Directory Users and Computers (ADUC) in Server Academy |
| Network simulation | Windows clients, a home router, DHCP settings and Windows command-line tools in Server Academy |

## Lab index

### Windows desktop support

| Lab | Skills practiced |
| --- | --- |
| [01 · High CPU usage](labs/01-windows-performance-high-cpu-process-troubleshooting.md) | Use Task Manager to identify high CPU usage and review startup apps |
| [02 · Local user administration](labs/02-local-windows-user-administration.md) | Manage local accounts and administrator privileges |
| [03 · Password and account issues](labs/03-password-account-state-troubleshooting.md) | Investigate sign-in failures and check account status |
| [04 · Windows networking](labs/04-basic-windows-network-troubleshooting.md) | Check TCP/IP settings and troubleshoot DNS resolution |
| [05 · Software installation](labs/05-software-installation-uac-troubleshooting.md) | Investigate installation failures involving User Account Control (UAC) and elevation |
| [06 · File and folder permissions](labs/06-ntfs-file-folder-permissions-troubleshooting.md) | Review NTFS permissions and access control lists (ACLs) |
| [07 · Device and driver issues](labs/07-device-manager-driver-troubleshooting.md) | Use Device Manager to investigate device and driver issues |
| [08 · Windows Update and system repair](labs/08-windows-update-system-repair-troubleshooting.md) | Troubleshoot Windows Update and use System File Checker (SFC) and DISM |

### Active Directory administration

| Lab | Skills practiced |
| --- | --- |
| [09 · User provisioning](labs/09-active-directory-user-provisioning.md) | Create domain accounts, configure attributes and verify organizational unit (OU) placement |
| [10 · Password resets and account unlocks](labs/10-active-directory-password-reset-account-unlock.md) | Choose the right action for three sign-in tickets |
| [11 · Account lifecycle](labs/11-active-directory-account-lifecycle.md) | Disable, enable and delete accounts under an HR request |
| [12 · Groups and membership](labs/12-active-directory-groups-and-membership.md) | Create a global security group and update membership after role changes |
| [13 · Organizational units](labs/13-active-directory-organizational-units.md) | Create an OU and move user and computer objects |
| [14 · Onboarding and offboarding](labs/14-active-directory-onboarding-offboarding.md) | Complete two HR tickets and verify the resulting directory changes |

### Networking

| Lab | Skills practiced |
| --- | --- |
| [15 · DHCP and APIPA troubleshooting](labs/15-windows-dhcp-apipa.md) | Identify a self-assigned IPv4 address, test lease renewal, restore DHCP service and verify the client configuration |

## How I troubleshoot

I start by checking who is affected and recording the symptoms. I use that evidence to decide whether to inspect a shared service or an individual workstation. After making a change, I repeat the original test and document the result.
