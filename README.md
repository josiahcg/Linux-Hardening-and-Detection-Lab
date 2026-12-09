# Linux Hardening and Detection Lab
 
A hands-on lab where I secure an Ubuntu server for a fictional engineering firm, attack it with failed SSH logins, find the evidence in the logs, then harden SSH and the firewall and test again.
 
It follows my [AWS IAM lab](https://github.com/josiahcg/aws-iam-least-privilege-lab) and my [Azure lab](https://github.com/josiahcg/Azure-Least-Privilege-and-Detection-Lab), and applies the same ideas (least privilege, detection and monitoring) to a Linux host.
 
## Goal
 
- Give three users only the access their job needs.
- Detect repeated failed SSH logins from the logs.
- Harden SSH and the firewall, then prove the attack no longer works.
- Write a simple script that flags repeated failed logins.
## Environment
 
| Item | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server | Ubuntu Server 26.04.1 LTS, VM `lab-server` (`192.168.56.101`) |
| Attacker | A full clone of the server, VM `lab-attacker` (`192.168.56.102`) |
| Network | Adapter 1: NAT (internet access for updates). Adapter 2: host-only network (VM to VM traffic) |
| Admin account | `josiah-lab-admin` on both machines |
 
I used Ubuntu Server, which has no graphical desktop, because real servers are managed from the terminal. All attack steps were run only against my own VMs on the host-only network.
 
## Scenario
 
An engineering firm shares one Linux server. Each person needs different access.
 
| User | Group | Needs | Must not |
|---|---|---|---|
| `eng-jane` (engineer) | `engineers` | Read and add files in `/srv/lab/designs` | Use `sudo`, read the auth log |
| `audit-john` (auditor) | `auditors` | Read files in `/srv/lab/designs` | Create, change or delete files |
| `sec-james` (security analyst) | `adm` | Read the auth log | Open the design files, use `sudo` |
 
## Part 1: Setup
 
**Goal:** two Ubuntu Server machines that can reach each other, with a clearly named admin account on each.
 
**1. Install the server.** I installed Ubuntu Server 26.04.1 LTS in VirtualBox with 2 GB of RAM and a 20 GB disk, and installed the OpenSSH server during setup.
 
**2. Create a dedicated admin account.** The installer account used my everyday name, so I created a separate admin user, `josiah-lab-admin`, and removed the original account once the new one worked.
 
```bash
sudo adduser josiah-lab-admin
sudo usermod -aG sudo josiah-lab-admin
sudo whoami                      # run as the new user, printed: root
sudo deluser --remove-home josiahcg
id josiahcg                      # printed: no such user
```
 
I tested `sudo` as the new user before deleting the old one, so I could not lock myself out of admin access.
 
**3. Rename the machine** so the prompt shows who I am and where I am logged in:
 
```bash
sudo hostnamectl set-hostname lab-server
sudo sed -i 's/ubuntu-lab/lab-server/g' /etc/hosts
```
 
**4. Update the system and install tools.**
 
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y acl ufw
sudo reboot
```
 
**5. Add a second network adapter.** The default NAT address (`10.0.2.15`) gives internet access but does not let two VMs reach each other. I added **Adapter 2** set to **Host-only Adapter** and checked it with `ip a`. Ubuntu configured it automatically, with `enp0s8` receiving `192.168.56.101`, so I did not need to write a netplan file.
 
**6. Build the attacker VM.** I cloned the server (full clone, new MAC addresses) and gave the clone its own identity so it does not duplicate the server's:
 
```bash
sudo hostnamectl set-hostname lab-attacker
sudo sed -i 's/lab-server/lab-attacker/g' /etc/hosts
sudo rm /etc/machine-id
sudo systemd-machine-id-setup
sudo rm /etc/ssh/ssh_host_*
sudo dpkg-reconfigure openssh-server
sudo reboot
sudo apt update && sudo apt install -y sshpass
```
 
The clone received its own address, `192.168.56.102`. `sshpass` is the tool I use in Part 3 to send repeated wrong passwords.
 
**7. Connection test.** From lab-attacker I ran ssh josiah-lab-admin@192.168.56.101. The login succeeded and the prompt changed to josiah-lab-admin@lab-server, which confirmed the two VMs can reach each other over the host-only network.
**Evidence:** [Setup screenshots](screenshots/setup.md)

### Create the groups and users

```bash
sudo groupadd engineers
sudo groupadd auditors

sudo adduser eng-jane
sudo adduser audit-john
sudo adduser sec-james

sudo usermod -aG engineers eng-jane
sudo usermod -aG auditors audit-john
sudo usermod -aG adm sec-james
```

`engineers` and `auditors` are new groups. `adm` is a built-in Ubuntu group that can read system logs, so I used it for the security analyst instead of creating another group.

### Create the shared folder

```bash
sudo mkdir -p /srv/lab/designs
sudo chown root:engineers /srv/lab/designs
sudo chmod 1770 /srv/lab/designs
```

`1770` gives the owner and the `engineers` group full access and everyone else none. The leading `1` is the sticky bit, which stops users deleting each other's files.

### Give auditors read-only access with an ACL

Normal Linux permissions only cover one owner and one group, so I used an ACL (access control list) to add a second group with different rights.

```bash
sudo setfacl -m g:auditors:rx /srv/lab/designs
sudo setfacl -d -m g:auditors:rx /srv/lab/designs
sudo setfacl -d -m g:engineers:rwx /srv/lab/designs
getfacl /srv/lab/designs
```

The `-d` lines set default ACLs, so files created later inherit the same access.

[Result](screenshots/ of `getfacl`

```text
# file: srv/lab/designs
# owner: root
# group: engineers
# flags: --t
user::rwx
group::rwx
group:auditors:r-x
mask::rwx
other::---
default:user::rwx
default:group::rwx
default:group:engineers:rwx
default:group:auditors:r-x
default:mask::rwx
default:other::---
```

| Entry | Meaning |
|---|---|
| `group::rwx` | The `engineers` group (the folder's group) can read, write and enter |
| `group:auditors:r-x` | Auditors can read and enter, but not write |
| `other::---` | Everyone else has no access |
| `default:` lines | New files and folders inherit the same rules |
| `flags: --t` | The sticky bit is set |
