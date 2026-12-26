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

## Part 2: Users, groups and least privilege
 
**Goal:** each person gets only the access their job needs.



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

[Result](screenshots/getfacl.md) of `getfacl`


| Entry | Meaning |
|---|---|
| `group::rwx` | The `engineers` group (the folder's group) can read, write and enter |
| `group:auditors:r-x` | Auditors can read and enter, but not write |
| `other::---` | Everyone else has no access |
| `default:` lines | New files and folders inherit the same rules |
| `flags: --t` | The sticky bit is set |

### Make new files belong to the engineers group
 
My first test showed a new file belonging to the creator's own group (`eng-jane`) instead of `engineers`. I added the setgid bit so new files inherit the folder's group:
 
```bash
sudo chmod g+s /srv/lab/designs
```
 
After this, a new file created by `eng-jane` showed `eng-jane engineers` in `ls -l`.
 
### Test results
 
I switched into each user with `sudo su - USERNAME` and ran the tests.
 
| Test | User | Command | Expected | Actual |
|---|---|---|---|---|
| Add a file to `designs` | `eng-jane` | `echo 'Turbine blade design v1' > /srv/lab/designs/plan.txt` | Allowed | Allowed, no error |
| Read the file | `eng-jane` | `cat /srv/lab/designs/plan.txt` | Allowed | Printed `Turbine blade design v1` |
| Read the auth log | `eng-jane` | `tail -n 3 /var/log/auth.log` | Denied | `Permission denied` |
| Use `sudo` | `eng-jane` | `sudo ls` | Denied | `sudo: I'm sorry eng-jane. I'm afraid I can't do that` |
| Read the file | `audit-john` | `cat /srv/lab/designs/plan.txt` | Allowed | Printed `Turbine blade design v1` |
| List the folder | `audit-john` | `ls -l /srv/lab/designs` | Allowed | Listed `plan.txt` |
| Add a file | `audit-john` | `touch /srv/lab/designs/x.txt` | Denied | `cannot touch '/srv/lab/designs/x.txt': Permission denied` |
| Edit the file | `audit-john` | `echo 'more' >> /srv/lab/designs/plan.txt` | Denied | `-bash: /srv/lab/designs/plan.txt: Permission denied` |
| List `designs` | `sec-james` | `ls /srv/lab/designs` | Denied | `ls: cannot open directory '/srv/lab/designs': Permission denied` |
| Read the auth log | `sec-james` | `tail -n 3 /var/log/auth.log` | Allowed | Printed three log lines |
| Use `sudo` | `sec-james` | `sudo ls` | Denied | `sudo: I'm sorry sec-james. I'm afraid I can't do that` |
 
All results matched what I expected.
 
### What I noticed
 
- **The group column does not show the auditor's access.** `ls -l` shows the group permissions as `rw-` (`-rw-rw----+`), yet `audit-john` can only read. His access comes from the ACL (the `+` at the end), so `getfacl` shows the real rules.
- **Linux cannot separate adding a file from overwriting it as cleanly as my Azure custom role did.** In Azure, the engineer could add files but not overwrite them. Here, the owner of a file can edit it, so `eng-jane` can overwrite her own `plan.txt`.
- **The `adm` group is broader than a true log-reader role.** It can read other logs besides the auth log, which is wider than the analyst needs. A tighter option would be a group with read access to that one file only.
- **The auth log records the admin's actions.** When I switched to `sec-james`, the log showed the `sudo su - sec-james` command and the session opening for that user. Switching accounts is visible to anyone who can read the log.

**Evidence:** [Permission screenshots](screenshots/permissions.md)


## Part 3: Baseline detection (before hardening)
 
**Goal:** attack the server while it still accepts password logins, then find the evidence in the log. This is my "before" result.
 
### Send failed logins from the attacker
 
From `lab-attacker`, six wrong passwords for a real user (`eng-jane`):
 
```bash
for i in $(seq 1 6); do
  sshpass -p 'wrong password' ssh -o StrictHostKeyChecking=no -o PubkeyAuthentication=no eng-jane@192.168.56.101 true
done
```
 
Then the same wrong password against four names, to see how SSH treats accounts that do and do not exist:
 
```bash
for u in admin test oracle backup; do
  sshpass -p 'wrong password' ssh -o StrictHostKeyChecking=no -o PubkeyAuthentication=no $u@192.168.56.101 true
done
```
 
`sshpass` supplies the password so the loop runs without typing, `-o PubkeyAuthentication=no` forces password login, and `true` is a harmless command that would run if the login succeeded. Each attempt printed `Permission denied, please try again.`

### What the log shows

I switched to `sec-james`, who is in the `adm` group so can read `/var/log/auth.log`, and searched it for the failed logins. There were ten: six for `eng-jane`, then one each for `admin`, `test`, `oracle` and `backup`. Screenshots: [baseline detection](screenshots/baseline-detection.md)

### Counting them

| What I wanted to know | Command | Result |
|---|---|---|
| How many failed logins | `grep -c 'Failed password' /var/log/auth.log` | 10 |
| Where they came from | `grep 'Failed password' /var/log/auth.log \| grep -oE 'from [0-9.]+' \| sort \| uniq -c` | All 10 from 192.168.56.102 |
| Which usernames | `grep 'Failed password' /var/log/auth.log \| grep -oE 'for (invalid user )?[a-zA-Z0-9_-]+' \| sort \| uniq -c \| sort -rn` | Table below |


| Count | Username | Real account? |
|---|---|---|
| 6 | eng-jane | Yes |
| 1 | admin | No, logged as invalid user |
| 1 | test | No, logged as invalid user |
| 1 | oracle | No, logged as invalid user |
| 1 | backup | Yes, it's a system account |

### What I found

- Every attempt came from 192.168.56.102, which is my attacker VM. The six `eng-jane` tries took about 16 seconds and the four other usernames about 10, going by the timestamps in the log.

- I expected `backup` to be marked invalid, but it wasn't. It's a real account that comes with Ubuntu (`backup:x:34:34:backup:/var/backups:/usr/sbin/nologin`), so the log treats it like eng-jane.

- The attacker gets the same `Permission denied` message whether the username exists or not. Only the log shows the difference.

- The server never tried to stop me. All ten attempts went through, and nothing would have changed if I had sent a thousand. That's what I fix in Part 4.

  ## Part 4: Hardening 

In Part 3 the server let anyone type as many password guesses as they liked. Passwords can be guessed. A key is a long file that can't be, so I switched the server to accept keys only. I also added a firewall, which is a set of rules about what is allowed to connect.

Before steps are taken to harden the firewall and SSH, I took snapshots of both servers so I had a copies to revert back to in case anything went wrong

### Step 1: Set up a key
 
An SSH key comes as a pair of files. The private one stays on the attacker VM and the public one goes on the server. The server checks that the two match, so there is no password to guess. It works like a house key instead of a PIN.
 
On `lab-attacker`:
 
```bash
ssh-keygen -t ed25519
ssh-copy-id eng-jane@192.168.56.101
```
 
The first command makes the pair (`ed25519` is a modern, secure type). The second copies the public half into `eng-jane`'s account on the server. It asked for her password one last time, because passwords still worked at this point. Then I tested it:
 
```bash
ssh eng-jane@192.168.56.101
whoami
```
 
I got in with no password prompt and `whoami` printed `eng-jane`.
 
I did this first on purpose. If I had turned passwords off before setting up a key, I would have had no way in over SSH

### Step 2: Tighten the SSH settings
 
On `lab-server` I created `/etc/ssh/sshd_config.d/10-lab.conf` with five settings:
 
| Setting | What it means |
|---|---|
| `PermitRootLogin no` | Nobody can log in directly as `root`, the all-powerful account |
| `PasswordAuthentication no` | Passwords are not accepted, only keys |
| `PubkeyAuthentication yes` | Keys are accepted |
| `MaxAuthTries 3` | Three wrong attempts on one connection, then the server hangs up |
| `LoginGraceTime 30` | You have 30 seconds to log in before the server hangs up |
 
I used a separate file instead of editing the main one. Ubuntu reads every file in that folder in alphabetical order and the first value it finds wins. Another file in there (`50-cloud-init.conf`) sets some of the same options, and mine starts with `10-`, so mine is read first.
 
Two checks before applying it:
 
```bash
sudo sshd -t
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|maxauthtries|logingracetime|pubkeyauthentication'
```
 
`sshd -t` checks the config for typos and prints nothing if it's fine. `sshd -T` prints the settings the server will really use, so I'm not just trusting what I typed in the file. All five matched. Then I applied it:
 
```bash
sudo systemctl reload ssh
```
 
`reload` applies the new settings without disconnecting anyone who is already logged in. I kept the server console open as a safety net while I tested from the attacker:
 
```bash
ssh eng-jane@192.168.56.101
ssh -o PubkeyAuthentication=no eng-jane@192.168.56.101
```
 
The first still logged me in with the key. The second pretends I have no key. The server refused it straight away with `Permission denied (publickey)` and never asked for a password. In Part 3, the same kind of attempt got a password prompt every time.


### Step 3: Turn on the firewall
 
A firewall decides which network traffic is allowed in. Ubuntu's simple tool for this is UFW.
 
On `lab-server`:
 
```bash
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```
 
- The first line allows SSH (port 22) from the lab network only. `192.168.56.0/24` means any address that starts `192.168.56`.
- The next two lines say that everything else coming in is blocked, and the server can still connect out.
- `enable` switches it on. I added the SSH rule first, because turning the firewall on with no SSH rule would have cut me off.
`status verbose` showed the firewall active, incoming denied, and one rule: `22/tcp` allowed from `192.168.56.0/24`. I checked that key login still worked afterwards, and it did.

### Step 4: Run the same attack again
 
I ran the two loops from Part 3 again, still from `lab-attacker`. Every attempt was refused with `Permission denied (publickey)`, and none of them asked for a password. Then I read the log as `sec-james`.
 
| | Before hardening | After hardening |
|---|---|---|
| Key login as `eng-jane` | Not set up | Works, no password |
| Password login | Accepted (it asked for one) | Refused, keys only |
| `Failed password` lines from the 10 attempts | 10 | 0 |
| What the log records instead | A failed password line per attempt | `Connection closed ... [preauth]` per attempt |
| Six attempts on `eng-jane` | About 16 seconds | About 1 second |
| Four attempts on the other names | About 10 seconds | Under 1 second |
 
`[preauth]` means the server closed the connection before any login was completed. The timings come from the first and last log lines of each run.
 
`grep -c 'Failed password'` now returns 12. Ten of those are from Part 3. The other two come from a typo I made earlier in this part, `eng0jane` instead of `eng-jane`, which asked for a password twice before I cancelled it. That happened while passwords still worked. None of the 12 are from the attack I ran after hardening.
 
### What I found
 
- **The attack got nowhere.** With passwords off, the attacker has nothing to guess. The server doesn't even offer a password prompt.
- **The attack is still visible.** `admin`, `test` and `oracle` still show up as `Invalid user` in the log. Hardening makes the attack fail, but it doesn't hide it, which is what the alerting in Part 5 relies on.
- **Refusals are faster.** The server drops the connection straight away instead of waiting for a password.
- **My admin account can't use SSH any more.** Only `eng-jane` has a key installed, so I do admin work from the VirtualBox console.
- **The firewall didn't stop this attack.** My attacker VM is on the allowed network, so it could still reach SSH. The SSH settings are what stopped it. The firewall would block other machines and other ports.
- **The key has no passphrase.** I left it off for the lab, which means anyone who got hold of that file could log in as `eng-jane`. On a real system I'd set a passphrase.
**Evidence:** [Hardening screenshots](screenshots/hardening.md)

  
## Part 5: Alerting
 
I wrote a small script that reads the log, counts failed SSH logins for each address, and writes an alert line if one address has failed five or more times. Then I set it to run every minute with cron, which is Linux's built-in scheduler.

### Step 1: Write the script
 
On `lab-server`, I created `/usr/local/bin/failed-logins.sh`:
 
```bash
#!/bin/bash
# Count failed SSH logins for each ip address and log an alert when threshold reached
LOG=/var/log/auth.log
ALERTS=/var/log/lab-alerts.log
THRESHOLD=5
 
grep -E 'Failed password|Connection closed by (authenticating|invalid) user' "$LOG" |
grep -oE '[0-9]{1,3}(\.[0-9]{1,3}){3} port [0-9]+' |
sort -u |
cut -d' ' -f1 |
sort | uniq -c |
while read count ip; do
  if [ "$count" -ge "$THRESHOLD" ]; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') ALERT: $count failed SSH logins from $ip" >> "$ALERTS"
  fi
done
```
 
Then I made it runnable with `sudo chmod +x /usr/local/bin/failed-logins.sh`.

How it works, one step at a time:
 
| Line | What it does |
|---|---|
| First `grep` | Picks out the log lines that mean a failed login. After hardening, a failed attempt shows up as `Connection closed by ... user`, not `Failed password`, so it looks for both |
| Second `grep` | Retrieves the address and source port, like `192.168.56.102 port 47318` |
| `sort -u` | Keeps one entry per connection (see below) |
| `cut`, `sort`, `uniq -c` | Keeps just the address, then counts how many connections came from each one |
| `while` loop | If an address has 5 or more, writes a dated alert line to `/var/log/lab-alerts.log` |

My first version counted every matching log line, and one attempt can leave more than one line. It reported 36 failed logins when the real number was 24. Every connection has its own source port, so keeping one entry per address and port counts each attempt once.

*note: Each SSH connection uses a random temporary port on the attacker machine (like 47318), and every log line from that attempt shares it. The script counts each unique address and port pair once, so it counts attempts rather than log lines.* 

### Step 2: Run it by hand
 
```bash
sudo /usr/local/bin/failed-logins.sh
sudo cat /var/log/lab-alerts.log
```

It wrote one alert: 24 failed SSH logins from `192.168.56.102`.

### Step 3: Schedule it with cron
 
```bash
sudo crontab -e
```
 
and added one line to root's schedule:
 
```
* * * * * /usr/local/bin/failed-logins.sh
```
 
The five stars mean every minute of every hour of every day. I checked it with `sudo crontab -l`. Without touching anything, a new alert line appeared at 14:29:01, which is cron running the script on the minute.

### Step 4: Attack again and watch the alert change
 
From `lab-attacker` I ran the six `eng-jane` attempts from Part 3 once more. Within a couple of minutes the alert count went up.
 
| Time | Alert says | What happened |
|---|---|---|
| 14:16:28 | 24 | I ran the script by hand |
| 14:29:01 to 14:40:02 | 24 | Cron ran it every minute |
| 14:41:01 onwards | 30 | Six new refused attempts, so six more connections |
 
When I had the screenshots I switched the schedule off with `sudo crontab -r` and checked it with `sudo crontab -l`, which said `no crontab for root`.
 
### What I found
 
- **The alert follows the attack.** The count went from 24 to 30, which is exactly the six new attempts.
- **The same alert repeats every minute.** The script re-reads the whole log each time, so it can't tell old failures from new ones.
  
I didn't set up `fail2ban`, which is the usual tool for blocking addresses automatically. It's on my list for next time.
 
**Evidence:** [Alert screenshots](screenshots/alerting.md)

## Issues and fixes
- Typing `"` produced `@` and `|` produced `~`. The VM used a UK layout but my keyboard is laid out like a US one (Windows had the same mismatch). I Fixed the Windows layout, used single quotes while testing, and set the VM to a US layout with `sudo loadkeys us` (lasts until reboot; the permanent fix is `sudo dpkg-reconfigure keyboard-configuration`).

## Conclusion
 
I built a two-machine lab and used it to attack, harden and watch a Linux server.
 
- **Access control:** engineers, auditors and a security analyst each got only the access they need, tested with groups, a sticky bit and ACLs.
- **The attack:** the server let me try ten wrong passwords without stopping me, and I found every one in the auth log with `grep`.
- **The hardening:** key-only SSH login, a limit of three tries and a firewall. The same attack was refused, with no `Failed password` lines from it, and the six attempts that took about 16 seconds took about 1.
- **The alerting:** a script and a cron job that raised an alert when an address failed five times, and counted six more after I attacked again.
**What I got wrong:** a lot of typos, mostly from a keyboard layout mismatch, and missing `sudo`. They're all in the Issues table. The two that taught me the most were the alert script counting 36 when the real number was 24, and my own `sudo grep` showing up as a failed login. Both reminded me to check a number against the evidence before trusting it.
 
**What I would do next:**
- Send the logs to a central system such as a SIEM, so they aren't only on the server being attacked.
- Make the script read only new log lines and use a time window, so it doesn't repeat old alerts.
- Add `fail2ban` to block addresses automatically, and put a passphrase on the SSH key.
- Give the analyst a group that can read only the auth log, instead of the wider `adm` group.

