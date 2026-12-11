# Active Directory Home Lab

Building a small Windows domain from scratch to practice the Active Directory tasks that come up constantly in help desk and desktop support work: creating users, resetting passwords, managing groups, joining machines to a domain, and applying Group Policy.

**Status:** 🚧 In progress — this repo documents the build as I go, with screenshots added at each milestone.

## Lab design

| Machine | Role | OS |
| --- | --- | --- |
| DC01 | Domain Controller (AD DS, DNS, DHCP) | Windows Server 2022 (evaluation) |
| CLIENT01 | Domain-joined workstation | Windows 11 (evaluation) |

- Hypervisor: VirtualBox (free)
- Domain: `corp.local`
- Network: VirtualBox internal network, so the lab is isolated from my home network
- DC01 static IP: `192.168.10.10` · DHCP scope: `192.168.10.100–192.168.10.200`

## Build checklist

### 1. Set up the virtual machines
- [ ] Install VirtualBox
- [ ] Download Windows Server 2022 and Windows 11 evaluation ISOs from Microsoft
- [ ] Create DC01 (2 vCPU, 4 GB RAM, 60 GB disk) and CLIENT01 (2 vCPU, 4 GB RAM, 60 GB disk)
- [ ] Attach both VMs to the same internal network

### 2. Build the domain controller
- [ ] Install Windows Server 2022 on DC01, set a strong Administrator password
- [ ] Rename the server to `DC01` and set its static IP to `192.168.10.10`
- [ ] Install the **Active Directory Domain Services** role
- [ ] Promote DC01 to a domain controller for a new forest: `corp.local`
- [ ] Install and configure **DHCP** with the scope above, handing out DC01 as the DNS server

### 3. Create the directory structure
- [ ] Create Organizational Units: `Employees`, `IT`, `Workstations`
- [ ] Create security groups: `IT-Admins`, `HelpDesk`, `All-Staff`
- [ ] Create test users (e.g. `jdoe`, `asmith`) in the Employees OU
- [ ] Practice the daily help-desk tasks: password reset, account unlock, disabling an account

### 4. Join the workstation
- [ ] Install Windows 11 on CLIENT01 and confirm it receives an IP from DC01
- [ ] Join CLIENT01 to the `corp.local` domain
- [ ] Sign in as a domain user and verify DNS and Group Policy apply

### 5. Group Policy practice
- [ ] Password policy: minimum length, complexity, lockout after failed attempts
- [ ] Map a shared drive for the All-Staff group
- [ ] Desktop restrictions for standard users (e.g. block Control Panel)
- [ ] Verify each policy with `gpupdate /force` and `gpresult /r` on CLIENT01

### 6. File services and permissions
- [ ] Create a shared folder on DC01 with NTFS permissions by group
- [ ] Test access as different users — allowed vs. denied
- [ ] Document how share permissions and NTFS permissions combine

## Skills practiced
- Active Directory Users and Computers (users, groups, OUs)
- Password resets, account lockouts, and account lifecycle tasks
- DNS and DHCP in a domain environment
- Group Policy creation, linking, and troubleshooting
- NTFS and share permissions
- Virtualization with VirtualBox

## Screenshots
*Added as each milestone is completed.*

---
*Maintained by James America Jr — CompTIA A+ Certified IT Technician.*
