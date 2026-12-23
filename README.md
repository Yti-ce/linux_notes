# linux_notes

Notes and labs from my 26-week Cloud / Linux / Networking plan (target: IT internship in Kuala Lumpur).

> **How this repo was made:** notes drafted with an AI tutor; all labs run and verified by me on my own VM. The terminal output, mistakes and troubleshooting entries are from my own sessions.

## Lab environment

| Item | Value |
|---|---|
| Host | Windows, 16 GB RAM |
| Hypervisor | VMware Workstation Pro 17 |
| Guest OS | Ubuntu Server 26.04.1 LTS (kernel 7.0) |
| VM resources | 2 vCPU, 4 GB RAM, 30 GB disk (LVM, ext4) |
| Network | NAT (VMnet8), DHCP via netplan |
| Access | SSH from Windows Terminal |

## Day 1 — Install Ubuntu Server and connect over SSH

1. Created a VM with "install the OS later" (skips VMware Easy Install), then attached the ISO.
2. Verified the ISO with SHA256 against the official `SHA256SUMS`.
3. Installed Ubuntu Server manually: default LVM layout, **OpenSSH server** enabled, no snaps.
4. Enabled DHCP on the NIC and applied it:
   ```bash
   sudo netplan set ethernets.ens33.dhcp4=true
   sudo netplan apply
   ip a show ens33
   ping -c 3 8.8.8.8
   ```
5. Connected from Windows:
   ```powershell
   ssh <user>@<vm-ip>
   ```
   Accepted the host key fingerprint on first connect (stored in `~/.ssh/known_hosts`).

Handbook: [Chapter 1](handbook/01-environment.md).

## Day 2 — Filesystem hierarchy and paths

Practiced FHS directories, absolute vs. relative paths, and `ls/cd/mkdir/touch/cp/mv/rm/find` in a sandbox directory `~/lab`. Command reference: [cheatsheet.md](cheatsheet.md). Handbook: [0.1–0.3](handbook/00-shell-basics.md), [1.7](handbook/01-environment.md#17-absolute-vs-relative-paths).

## Day 3 — Users, groups and permissions

Created users `alice`, `bob`, `carol` and group `dev`, built a shared directory `/srv/dev` (`root:dev`, `770`) and verified access as each user. Covered `chmod` (symbolic and numeric), `chown`, `useradd`, `groupadd`, `usermod -aG`, `umask`. Lab record: [permissions-lab.md](permissions-lab.md). Handbook: [Chapter 2](handbook/02-permissions.md).

## Day 4 — Package management with apt

Refreshed the index (`apt update`, mirror `my.archive.ubuntu.com`, release codename `resolute`), inspected `tree` with `apt show` (125 kB), installed it, used it on `/srv` and removed it. `tree /srv` as `admin123` showed `dev [error opening dir]` because `/srv/dev` is `root:dev 770` and `admin123` falls under *others*; `sudo tree /srv` listed `alice.txt`. Confirmed `openssh-server` is installed with `apt list --installed`. Commands: [cheatsheet.md](cheatsheet.md#package-management-with-apt-day-4). Handbook: [1.6](handbook/01-environment.md#16-packages-with-apt).

## Day 5 — Viewing text, redirection and pipes

Used `cat/head/tail/less` on `/etc/passwd` and `/var/log/syslog`, wrote files with `>` (overwrite) and `>>` (append), and chained commands with `|`, `grep`, `grep -v`, `wc -l` and `sort`. Completed 15 pipe exercises, e.g. counting login users (`grep bash /etc/passwd | wc -l` → 5) and cron runs in syslog. Commands: [cheatsheet.md](cheatsheet.md#viewing-text-redirection-and-pipes-day-5). Handbook: [0.4–0.5](handbook/00-shell-basics.md#04-viewing-text--day-5).

## Day 6 — vim and nano

Learned vim's Normal vs Insert mode (`i`/`A`/`o` to type, `Esc` to stop), `x`, `dd`, `:wq`, `:q!`, and finished vimtutor Lesson 1. Edited a real config file, `~/.vimrc` (`set number`, `set mouse=`). Saved and exited a file in nano (`Ctrl+O`, `Ctrl+X`). Commands: [cheatsheet.md](cheatsheet.md#editing-files-vim-and-nano-day-6). Handbook: [0.6](handbook/00-shell-basics.md#06-editing-files-vim-and-nano--day-6).

## Day 7 — Week 1 quiz

20 hands-on questions on the VM, closed book, in 4 rounds: files and paths, users and permissions, apt and pipes, vim. **17/20 correct**, but 11 needed a look at the cheat sheet.

| Round | Result | Missed or looked up |
|---|---|---|
| Files and paths | 4/5 | `ls -l /quiz` instead of `~/quiz` (absolute vs relative); looked up `mkdir`, `mv` |
| Users and permissions | 3/5 | `chmod 620` instead of `640` (group read = 4, not 2); could not recall `chown`; looked up `id`, `useradd -m` |
| apt, redirection, pipes | 5/5 | looked up `apt update`, `apt install`, `>`/`>>`, `head -n`; did not know how to use `tree` |
| vim | 5/5 | nothing (`o`, `Esc`, `dd`, `:wq`, `:q!`) |

Milestone "basic admin tasks on my own": **mostly met**. vim and pipes are solid; permissions are the weak spot, so I rewrote them in depth: [permissions-guide.md](permissions-guide.md). Weak items are marked ⚠️ in [cheatsheet.md](cheatsheet.md).

## Day 8 — Processes

Warm-up (closed book): `chmod 640` ✅, `chown root:root` needed a reminder, `head -n 3` ✅. Listed processes with `ps` and `ps aux | grep`, created a high-CPU process with `yes > /dev/null &`, found it with `top` (99.7% = one of two cores) and `ps aux | grep`, and stopped it with `kill` (SIGTERM → `Terminated`) and `kill -9` (SIGKILL → `Killed`). Handbook: [Chapter 1](handbook/01-environment.md), [Chapter 3](handbook/03-processes.md).

## Day 9 — systemd

Installed nginx and saw that `start`/`stop` (now) and `enable`/`disable` (at boot) are independent. Wrote a custom service (`timestamp.sh` + `timestamp.service`) that logs the time every minute; its first start hit `start-limit-hit` because of a typo (`ture`), found by reading `status` and the script. Rebooted: nginx and the custom service both came back on their own. Handbook: [Chapter 4](handbook/04-systemd.md).

## Day 10 — Shell scripting

Learned exit codes (`$?`, 0 = success, 127 = command not found), variables, arguments (`$1`, `$#`), `$(...)`, `[ ]` tests, `if`/`else`, `for` and functions. Built three scripts step by step: [`backup.sh`](handbook/scripts/backup.sh), [`rename.sh`](handbook/scripts/rename.sh), [`disk_alert.sh`](handbook/scripts/disk_alert.sh). Testing found real bugs: a backup script that printed "created" and returned 0 when tar had failed, a `[ -d"$1" ]` test that was always true, and `"dir"` without `$`. Handbook: [Chapter 5](handbook/05-scripts.md).

## Day 11 — Logs and troubleshooting

Warm-up: could not write `ls -l /srv` (absolute path) or change only a file's group (`sudo chown :adm f`); `chmod 640` right. Rebuilt the Chapter 2 permissions lab from scratch with new names (`tom`, `jerry`, `eve`, group `ops`, `/srv/ops` 770): all checks passed ([2.9](handbook/02-permissions.md#29-rebuild-check-day-11)). Then `journalctl` (`-u`, `-n`, `-b`, `--since/--until`, `--no-pager`) and three failures caused on purpose and fixed from the logs: nginx config syntax error, port 80 already in use (`ss -tlnp`, `kill`), and a missing execute bit on the custom service (`203/EXEC`). Also traced a real nginx restart to a system update. Handbook: [Chapter 6](handbook/06-logs.md).

## Day 12 — Text processing and log analysis

Warm-up: absolute path and pipe right; used `head` where `tail` was asked. Generated 159 requests with `curl` in a `for` loop (plus browser refreshes from Windows), read the access log field by field, and counted status codes and top IPs with `awk | sort | uniq -c | sort -rn | head`; `sed 's/old/new/'` for replacing text. Wrapped it in [`log_report.sh`](handbook/scripts/log_report.sh) with a missing-file check. Handbook: [6.6](handbook/06-logs.md#66-log-analysis-nginx-access-log-day-12).

## Day 13 — Scheduled jobs with cron

First pass on 11-13, redone from scratch on 11-16. Warm-up: `head` for "last lines" again, `--since` missing its `--`; `chown admin123 f` right. Found the backup test job still running every 2 minutes (108 archives), fixed it to `0 2 * * *` and cleaned up with `ls` before `rm`. Added timestamps to `disk_alert.sh` output, compared terminal and cron PATH (same on this Ubuntu, via `/etc/environment`), and broke cron twice on purpose: a bare script name (`not found`) and an unescaped `%` (command cut short, output discarded; found in `journalctl -u cron`). Handbook: [Chapter 7](handbook/07-cron.md).

## Day 14 — Week 2 quiz and troubleshooting drill

**Quiz: 6/20** (closed book, 4 rounds of 5).

| Round | Result | Missed |
|---|---|---|
| Processes and systemd | 1/5 | `systemctl` verb order and `enable` vs `enabled`; `ss -tlnp`; `journalctl -u`; `daemon-reload` after editing a unit file |
| Shell scripts | 2/5 | `#!` written as `!#`; `( )` instead of `[ ]` in `if`; `$0` / `$?`; `chmod +x` without a file name |
| Text processing | 1/5 | `cat` instead of `tail -f`; `awk '{print $1}'`; `uniq -c` vs `wc -l`; `sed 's/foo/bar/g'` |
| cron and permissions | 2/5 | `journalctl -u cron`; ⭐ `chown :ops` written as `chmod` (5th time) |

Week 1 was 17/20, week 2 is 6/20: services, logs and text tools need repetition, not new material. Weak spots are marked ⭐ in [cheatsheet.md](cheatsheet.md) and go into the daily warm-up.

Then five failures caused on purpose and fixed from the handbook only: nginx config error, disk filled to 97%, shared directory with the wrong group, port 80 taken by another program, cron job whose script lost `x`. All five fixed; the three ⭐ commands were each used correctly at least once. Gaps found in the handbook (`du`, hidden files, `sudo nano` for root-owned configs) are now covered. Handbook: [Appendix A](handbook/appendix-a-troubleshooting.md).

## Day 15 — Network layers and packet capture

Warm-up (closed book): `tail -n 5` ✅; ⭐ `ss -tlnp` right but `grep : 22` (stray space); ⭐ `daemon-reload` remembered but given a service name and no `sudo` on restart. Learned the TCP/IP and OSI models, captured a ping with `tcpdump` (8 packets, saved as `ping.pcap`), copied it to Windows with `scp` and marked the link, network and ICMP layers in Wireshark. Found that the destination MAC is the NAT gateway's (`ip route`, `ip neigh`), not Google's, and that the reply's TTL of 128 points to VMware NAT on the Windows host. Handbook: [8.1](handbook/08-networking.md#81-layers-and-packet-capture).

## Day 16 — IP addresses and subnets

Warm-up: ⭐ `chown :dev /srv/dev` right (second time in a row); `df -h /` right but `du` without `sort -h`; `unique` for `uniq`. Learned IPv4 structure, CIDR prefix vs subnet mask, network and broadcast addresses, and the block-size method. Worked out my VM's network (`192.168.207.0/24`, broadcast `.255`, 254 hosts) and matched it with `ip addr` (`brd`) and `ip route`. **10/10** on the closed-book subnet questions after four mistakes while learning (2⁷, wrong block size, range start, misread prefix). Handbook: [8.2](handbook/08-networking.md#82-ip-addresses-and-subnets).

## Day 17 — Routing, gateways and NAT

Warm-up: ⭐ `sudo ss -tlnp | grep :80` right (first time closed book); `journalctl -u nginx -n 20 --no-pager` right; /24 answered as 255 addresses / 253 usable (it is 256 / 254). Read the VM's routing table (`ip route`, `ip route get`), traced the path to 8.8.8.8 (first hop = VMware NAT gateway `.2`), and found the two NATs between the VM and the internet (`curl ifconfig.me`, `ipconfig`). Found a second, hand-added default route on Windows (VMnet1, metric 291) that loses to Wi-Fi (metric 200). Built two networks and one router in Packet Tracer: `ping` across with TTL 127, `tracert` shows the gateway first, and removing PC0's gateway breaks only cross-network traffic. Handbook: [8.3](handbook/08-networking.md#83-routing-and-nat).

## Day 18 — DHCP and ARP, week review

Warm-up: ⭐ `daemon-reload` remembered but spelt `deamon`; ⭐ `chown :ops /srv/ops` right for the third time but without `sudo`; skipped the gateway question. Read the VM's ARP cache (`ip neigh`: `.1` Windows, `.2` gateway, `.254` DHCP server, matched by MAC) and its DHCP lease (`networkctl status`, `journalctl -u systemd-networkd`), including two `lease lost` → `acquired` cycles that gave back the same `.130`. In Packet Tracer, made the router a DHCP server (PC0 got `.10`, the first address after the excluded `.1–.9`) and watched Discover → Offer → Request → Ack in Simulation mode. Lost the router config with Power Cycle and learned `copy running-config startup-config`. Handbook: [8.4](handbook/08-networking.md#84-dhcp-and-arp).

**Week review (Days 15–18).** Most useful: starting to use the network for real (ICMP, Wireshark, DHCP, routing) instead of only learning commands. Still weak: commands I recognise when I see them but can't write from memory, so the warm-up now also picks one command not tested for a while. Pace stays the same: one new idea at a time, then hands-on in the VM or Packet Tracer.

## Day 19 — DNS

Warm-up (new format: weak point + recent mistakes + older commands): ⭐ `daemon-reload` spelt right; `/27` question all right; `/25` right but 125 usable instead of 126; `find` by name and `tar -czf` not known (now on the weak-points list); `chmod 750` right. Followed a lookup from the VM: `127.0.0.53` (systemd-resolved) → `192.168.207.2` (VMware NAT, also the DNS server from DHCP) → upstream. Watched a TTL count down, queried A / AAAA / MX / CNAME / NS records, and walked root → .com → ns2.google.com with `dig +trace`. `+trace` first timed out because the local forwarders don't answer `. NS`; asking `@8.8.8.8` proved the network was fine. Added a name to `/etc/hosts` and saw that the local stub reads it but an outside DNS server does not. Handbook: [8.5](handbook/08-networking.md#85-dns).

## Day 20 — Ports and TCP connections

Warm-up 3/5: ⭐ `ss -tlnp` right, /25 = 128/126 right, `chmod 750` right; `find` (wrote `/etc/*.conf &2>`) and `tar -czf` still wrong. Reviewed Day 19 DNS by answering questions: forwarder vs recursive resolver vs authoritative, root → .com → authoritative, A vs NS, why `+trace` fails at `. NS`, one server asked per level. Finished the Windows hosts lab (`ssh admin123@ubuntu-lab`). Read `ss -tlnp` (`0.0.0.0` vs `127.0.0.53%lo`), captured a full HTTP connection (handshake → data → close) and a 2-packet UDP DNS query; saw the client's ephemeral port change every time. Handbook: [8.6](handbook/08-networking.md#86-ports-and-connections).

## Day 21 — HTTP and HTTPS

Read a full request/response with `curl -v`, a 404, and the matching `access.log` lines. Captured a password in plain HTTP with `tcpdump -A`. Made a self-signed certificate, served nginx on 443, saw curl refuse it (`SEC_E_UNTRUSTED_ROOT`) and accept it with `-k`; compared my cert with google.com's using `openssl s_client` (subject = issuer → self-signed vs a CA chain). Captured HTTPS: password gone, site name still visible in the ClientHello (SNI). Milestone: one-page "what happens when you type a URL". Handbook: [8.7](handbook/08-networking.md#87-http-and-https), [Appendix B](handbook/appendix-b-what-happens-url.md).

## Day 22 — Network configuration

Warm-up 3/5: ⭐ `daemon-reload` right, `tar -czf` right for the first time, cron line right; `find -name /*.conf` (extra `/`) and nginx access records looked up with `journalctl` instead of `access.log`. Reviewed Day 21 by filling in the "type a URL" chain (4/6, then fixed), private vs public key, what HTTPS hides. Took a snapshot, set a static IP `192.168.207.50` with netplan (lost ssh once by running `netplan try` over ssh; redid it in the console), updated the Windows hosts entry, then gave the host-only NIC `ens37` `192.168.50.10` and reached the VM from Windows over both networks. Handbook: [Chapter 9](handbook/09-network-config.md).

## Day 23 — SSH hardening

Warm-up 1.5/5: ⭐ `ss -tlnp | grep :22` right; `find -name *.conf` without quotes; `scp`, `sed 's///g'` and finding a PID with `ps aux | grep` not known (these three now go into every warm-up). Made an `ed25519` key on Windows, put the public key into `authorized_keys` (700/600 — nobody else may add a key), added a `ssh lab` alias, then turned off password and root login with my own `sshd_config.d/00-hardening.conf` (cloud-init's `50-` file said `PasswordAuthentication yes` and would have won over the main file). Verified from a new window: key in, password and root refused with `Permission denied (publickey)`. Reached nginx through `ssh -L 8080:localhost:80 lab`; access.log showed `127.0.0.1` (loopback). Handbook: [Chapter 10](handbook/10-ssh-hardening.md).

## Day 24 — Firewall

Found an extra open door first: nginx's Day 20 test site on `0.0.0.0:8080` (DNS on 53 is loopback-only). Installed nmap on Windows (first ran `winget` inside the VM, then typed `Namp`) and scanned: 22/80/443/8080 all `open`. Set `default deny incoming`, allowed 22 before `ufw enable`, then 80 and 443; rescan showed 8080 `filtered` (I guessed `closed` — ufw drops silently, no RST). Read the iptables rules behind ufw: `Chain INPUT (policy DROP)`, `ACCEPT ... dpt:22` in `ufw-user-input`. Deleted the 80 rule on purpose and troubleshot inside-out: nginx running → `ss -tlnp` listening → `curl localhost` 200 → ufw has no 80; proof in `journalctl -k` `[UFW BLOCK] SRC=192.168.207.1 DPT=80 SYN` (retransmitted 3×). Re-allowed 80, page back. Handbook: [Chapter 11](handbook/11-firewall.md).

## Day 25 — Week 4 review: troubleshooting drills

Warm-up 2/5 + a half: `daemon-reload` right for the 3rd time in a row (dropped from ⭐); `sed` without `g`; `scp ~/backup.tar.gz:lab .` (host:path the wrong way round, now `scp lab:~/backup.tar.gz .`); `ps aux | grep sshd` right; `tail -n 30` right but `~/var/log/...` instead of `/var/log/...`. ⭐ list now: `chown :group`, `ss -tlnp`, `sed s///g`, `scp host:path`, `find -name "*.conf"`, `ip -br addr`.

Four failures broken by someone else, fixed from the symptom only: wrong IP on the host-only NIC (`ip -br addr`), an sshd typo that gave `Connection refused` (`journalctl -u ssh` → file and line; why open sessions survive a restart), a ufw DENY above an ALLOW (first match wins; ufw keeps one rule per condition), and a wrong Windows hosts entry (IP works, name doesn't → `ping` shows the resolved IP). Why the first ping after a fix times out: ARP. Handbook: [Appendix A.7–A.11](handbook/appendix-a-troubleshooting.md#a7-second-nic-unreachable-wrong-ip-in-netplan); chapters 1, 3, 4 got the Commands / Mistakes sections the later chapters have.

VLANs in Packet Tracer: four PCs in one subnet, split into VLAN 10 and 20 → same subnet but no ping across (the ARP broadcast stays inside its VLAN). Added a second switch: without a trunk only VLAN 1 crosses the link; with `switchport mode trunk` (802.1Q tags) VLAN 10 reaches the other switch and VLAN 20 stays separate. Handbook: [8.8](handbook/08-networking.md#88-vlans-and-trunks).

**Week review (Days 19–25).** Most useful: real network work (DNS, static IP, SSH, firewall, breaking and fixing) rather than only commands, though the commands are the base. Still weak: the troubleshooting path isn't automatic yet and many commands aren't fluent, so from now on every day includes one real failure scenario. Pace unchanged.

## Day 26 — Network troubleshooting method (bottom-up)

Warm-up 4/5: `sed 's/http/https/g'` with the `g` this time, `scp lab:/var/log/nginx/access.log .` right way round, `ps awx | grep sshd` works (standard: `ps aux`), `ip -br addr` right; `find /etc ".conf"` wrong again (no `-name`, and the question asked for `*.yaml`).

Bottom-up checklist: `ip -br addr` → `ip route` + ping the gateway → `ping 8.8.8.8` (an IP, so DNS is ruled out) → `dig name` vs `dig @8.8.8.8 name` (`resolvectl status` shows which DNS server) → `curl` / `ss -tlnp`. Error words tell the layer: `Network is unreachable` (no route), `Destination Host Unreachable` (nobody answers ARP), timeout (dropped), `Connection refused` (nobody listening). Explained it back in my own words; step 3 was wrong (put `resolvectl` there) and re-learned. Drill: "apt update doesn't work" → gateway changed to `.99` in netplan → fixed with `netplan try`, verified up to `sudo apt update`. Handbook: [Appendix A Part 2, A.12–A.14](handbook/appendix-a-troubleshooting.md#part-2--network-troubleshooting-flow-day-26-2026-11-23).

## Day 27 — nginx reverse proxy and load balancing

Warm-up 5/5: `find /etc -name "*.yaml" 2>/dev/null` right for the first time, `sudo netplan try`, `scp lab:~/notes.txt .`, `sed 's/8080/9090/g'`, `ps aux | grep nginx` (3rd time in a row).

Reverse proxy = nginx is the only entry point and opens its **own** connection to the backend, so the backend logs `127.0.0.1` and the real client (`192.168.207.1`) is only in nginx's access log. Started two Python backends on `127.0.0.1:8001/8002`, put nginx in front with an `upstream` group (replacing the `default` site on 80). First run gave `A A B A`: 2 worker processes each kept their own round-robin counter; `zone backends 64k;` → strict `A B A B` from the VM and from Windows. Drill: one backend down → no client errors (nginx retries the other); both down → `502 Bad Gateway` → nginx alive → `error.log` `Connection refused ... upstream` → `ss` empty → restarted. Summarised `refused` vs `unreachable` vs timeout. Handbook: [Chapter 12](handbook/12-reverse-proxy.md), [A.15](handbook/appendix-a-troubleshooting.md#a15-502-bad-gateway-backends-down); config: [`handbook/configs/nginx/lb-lab`](handbook/configs/nginx/lb-lab).

## Day 28 — Phase 1 milestone: quiz, rebuild from the handbook, hardening

**Quiz (closed book):** 12/20 on Day 28 (Day 14 was 6/20), plus 12/25 on a second set covering what the first one missed. Pattern: the commands drilled every day (`chown :ops`, `ss -tlnp`, `find -name`, `sed s///g`, `scp`) were right; things learned once and not repeated were mostly gone (`tail -f`, `df`/`du`, `$?`, `usermod -aG`, `tar -xzf`, `:q!`, `> f 2>&1`, `grep -r`, `tcpdump`, DNS record types). Those are now on the daily warm-up list.

**Rebuild:** a second VM `rebuild` (`192.168.207.60`) built with nothing but the handbook: install → static IP → key-only ssh → nginx 80/443 → ufw → reboot check, all passed. Ten gaps found on the way (empty CD drive → PXE boot, refused installer mirror, running ssh inside the VM, hosts name vs ssh alias, PowerShell `curl`, `ssh -t` for sudo…) and fixed in the handbook. **Drill:** names stopped resolving → bottom-up → `dig` `127.0.0.53#53: connection refused` but `dig @8.8.8.8` fine → `ss -ulnp` empty → `systemd-resolved` cleanly stopped → started. **Hardening** from How-To-Secure-A-Linux-Server: `AllowGroups sshusers`, `MaxAuthTries 3`, `LoginGraceTime 30`, `ufw limit 22/tcp`; listed what I skipped and why. Handbook: [Appendix C](handbook/appendix-c-rebuild-test.md), [A.16](handbook/appendix-a-troubleshooting.md#a16-names-dont-resolve-local-dns-resolver-stopped), [10.8](handbook/10-ssh-hardening.md#108-compared-with-how-to-secure-a-linux-server-day-28), [11.9](handbook/11-firewall.md#119-rate-limit-ssh-compared-with-how-to-secure-a-linux-server-day-28).

## Day 29 — Weak-spot review, full-disk drill, Git basics

**Review (closed book):** 15 questions on the Day 28 weak list, 9/15. Still weak: `usermod -aG`, `> f 2>&1`, `grep -ri`, DNS record types (A / CNAME / MX), `ip neigh`, vim `:q!`. Re-learned DNS records with `dig` and `2>&1` with `ls`.

**Drill:** on `rebuild`, writes failed with `No space left on device`; `df -h /` 100%. `du -sh /var/* | sort -h` → `/var/lib` 20G, but its visible subdirectories added up to ~300 MB → `ls -lah /var/lib` → hidden `.pkgcache` with a 20 GB file → removed → 27%. Lesson: totals that don't add up = hidden files. Fixed a handbook gap: second ssh alias with `Add-Content`, not `Set-Content` (which overwrote `Host lab`). Ran `shellcheck` on the four scripts: one `SC2086` in `backup.sh`, now `"$name"`.

**Git (Phase 2 starts):** `git config --global`, `init` → `status` → `add` → `commit`, the three areas (working directory / staging / repository), `diff` vs `diff --staged`, `log --oneline`, `clone`. Mixed up the three areas and what `--staged` shows; on the next warm-up. Handbook: [A.17](handbook/appendix-a-troubleshooting.md#a17-disk-100-full-hidden-directory), [10.3](handbook/10-ssh-hardening.md#103-client-alias-sshconfig), [Chapter 5](handbook/05-scripts.md); Git commands: [cheatsheet.md](cheatsheet.md#git-basics-day-29).

## Day 30 — cron drill, Git branches and merge conflicts

**Warm-up (closed book, first day back after a week):** 2/7. Right: `scp a.sh rebuild:~`, `chmod 755`. Wrong: `git diff` / `git diff --staged`, `>> run.log 2>&1` (wrote `2&>1`), `usermod -aG ops tom` + `id tom`, `du -sh /var/* | sort -h`, `sed -i 's/http/https/g'`. All five go on the next warm-up.

**Drill:** a cron job wrote nothing. Ran the script as admin123 → `Permission denied` → `ls -l` showed no `x` → `chmod 755`; then the error moved to `line 2: beat.log: Permission denied` → log directory owned by root → `chown -R admin123:`. Mistakes: treated "works with `sudo`" as fixed, tried `744` (owner-only `x`) and `746` (world-writable log). Lesson: a cron job runs as the crontab's owner — reproduce as that user. [A.18](handbook/appendix-a-troubleshooting.md#a18-cron-job-writes-nothing-missing-x-and-root-owned-log-directory).

**Git:** Learn Git Branching levels 1–3, then on `rebuild` in `~/git-practice`: `git switch -c feature`, commits on two branches, **fast-forward** (one branch is an ancestor of the other → only the label moves) vs **merge commit** (branches diverged → new commit with two parents), `git log --oneline --graph --all`. Merge conflicts: (1) same line in `README.md` — left the words `HEAD` / `feature` after deleting only the symbols, fixed after reading the whole file; (2) `main.txt` — `git merge --abort`, then resolved keeping feature's version; (3) `app.conf` — changes on different lines merged **without** a conflict. Notes: [cheatsheet.md](cheatsheet.md#git-branches-and-merge-conflicts-day-30). Moved to next session: `.gitignore`, teach-back on merging, re-test of the five warm-up misses.

## Day 31 — .gitignore, first pull request, Wireshark HTTP lab

**Re-test of Day 30 misses (closed book):** 3/5. Now right: `>> backup.log 2>&1`, `sudo du -sh /home/* | sort -h`, `sed -i 's/8080/9090/g'`. Still off: `git diff --staged` (wrote `--stage`), `sudo usermod -aG dev jerry` + `id jerry` (wrote a stray `chmod`, no `sudo`, no check). Teach-back on merging: missed when a merge commit is made, and that resolving ends with `git add` + `git commit` (`--abort` is giving up, not resolving).

**.gitignore:** `.env` and `*.log` in `~/git-practice`. My first try contained `* .log` and a lone `*` (typos in `printf`), so `.gitignore` ignored itself; `cat -A` showed it, `git check-ignore -v <file>` named the exact rule. A wrong `.gitignore` gives no error — verify it.

**Drill:** Windows browser timed out on `rebuild`; checked network → nginx → `ss` → `ufw status`, found a `DENY` from `192.168.207.1` above the `ALLOW`, deleted it by number. [A.19](handbook/appendix-a-troubleshooting.md#a19-website-times-out-from-windows-again-deny-rule-on-top).

**GitHub:** `git pull` on `rebuild` brought in PRs #27–#29 (fetch + merge, fast-forward). New ed25519 key for GitHub, `ssh -T git@github.com`, remote switched to `git@github.com:...`. Then my own PR: branch → commit → `git push -u` → PR [#30](https://github.com/Yti-ce/linux_notes/pull/30) (`.env`, `*.log` in this repo's `.gitignore`) → merged → `pull` → `git branch -d`. Mixed up `git pull` (a command: fetch + merge) with a pull request (a GitHub page). Fork and issues: concepts only. Notes: [cheatsheet.md](cheatsheet.md#remote-push-pull-and-pull-requests-day-31).

**Wireshark Lab 1 (Kurose & Ross, HTTP v9.0), parts 1–2:** captured on WLAN, filter `http && ip.addr == 128.119.245.12`. Found the request/status line vs headers, `Accept-Language`, `Last-Modified`, `Content-Length: 128`; conditional GET: the second request carried `If-Modified-Since` equal to `Last-Modified`, the server answered `304 Not Modified` with no body. Slow start: picked the wrong interface, then read the response of an unrelated app (Quark browser telemetry to another server) — check `[Request in frame]` / `Full request URI` first. Parts 3–5 optional. Notes: [cheatsheet.md](cheatsheet.md#http-in-wireshark-day-31).

## Days 32–33 — sshd key drill, Python venv and basics, port check v1

**Warm-up (closed book):** 2/5. Right: `sudo usermod -aG ops tom ; id tom`, `sudo ss -tlnp | grep :80`. Missed: `git diff --staged` (wrote `git diff app.py`), `grep -ri "proxy_pass" /etc/nginx` (missing `-r`, swapped word/path), `tar -xzf backup.tar.gz -C /tmp/restore` (wrote `-czf` without `-C`). All misses are now automatically repeated daily until right 3 times in a row.

**Drill:** `ssh lab` failed with `Permission denied (publickey)` → skipped bottom-up network checks → `sudo journalctl -u ssh -n 20 --no-pager` showed `bad ownership or modes for file .../authorized_keys` → `ls -l` showed `666` (`-rw-rw-rw-`, first misread as missing `x`) → `chmod 600 ~/.ssh/authorized_keys` → new PowerShell `ssh lab` succeeded. [A.20](handbook/appendix-a-troubleshooting.md#a20-ssh-key-login-refused-authorized_keys-mode-666).

**Python basics (compressed Days 32–33):** `my.archive.ubuntu.com` refused port 80, so switched `/etc/apt/sources.list.d/ubuntu.sources` to `archive.ubuntu.com` with `sed -i` and installed `python3-venv`. Created and activated `.venv` in `~/py-practice`, verified `which python` and `PATH`, then practiced types (`str`/`int`/`float`/`bool`), f-strings, `if/elif/else`, `for`/`while`, `def`/`return`, and `try/except`. Built `port_check.py` v1 incrementally (`socket.create_connection`, `except OSError`, failure counter, and `sys.exit(1)` verified with `echo $?`). Closing check 2.5/4 (missed `venv` commands and Ubuntu's `ssh` service name). Notes: [cheatsheet.md](cheatsheet.md#python-basics-and-venv-days-3233).

## Days 34–35 — Python data structures, nginx log stats v1, syntax quiz

**Warm-up (closed book):** 2/5. Right: `grep -ri "PermitRootLogin" /etc/ssh`, `mv test-1.py test_1.py` + `700`/`600`. Missed: `venv` commands, `git diff --staged` (missing `d`), `tar -xzf logs.tar.gz -C /tmp/out`.

**Data structures & `log_stats.py` v1:** Practiced `dict.get()`, `set`, list comprehensions, `collections.Counter`, and `with open(...)` + `line.split()`. Generated 15 local nginx requests (10 × `200`, 5 × `404`), verified log columns (`parts[0]` = IP, `parts[8]` = status code), and built `log_stats.py` v1 to report total requests, top IPs, and status code counts with `FileNotFoundError` handling.

**Python syntax quiz (closed book): 4/5 (passed).** Right: all three `venv` commands (first time all right), `counts[code] = counts.get(code, 0) + 1`, list comprehension for even numbers, `open("app.log", "r")` + `FileNotFoundError`. Missed: `len(set(ips))` (added to weak-points). Notes: [cheatsheet.md](cheatsheet.md#python-data-structures-files-and-counter-days-3435).

## Days 36–37 — Permissions 3-layer drill, `sys_check.py`, algorithms #1–#2

**Warm-up (closed book):** 3.5/5. `venv` three commands right 3 times in a row (graduated!). `len(set(ips))` and `git diff --staged` right 2nd time in a row. Missed: `tar -xzf` `-f`/`-C` argument order, `du` missing `2>/dev/null`.

**Drill:** `/tmp/ops-fault` had three stacked permission traps — directory mode `644` (missing `x` caused `ls -l` to show `?` metadata), script missing `x`, and `chown` missing `-R` on subdirectories. Fixed layer by layer and verified as non-root. [A.21](handbook/appendix-a-troubleshooting.md#a21-permission-denied-in-tmpops-fault-missing-directory-x-script-x-and-chown--r).

**`sys_check.py` (in `~/ops-toolkit`) & algorithms:** Hand-wrote `sys_check.py` combining `pathlib.Path`, `json.loads`/`dumps`, `argparse` (`--config`, `--json`), `subprocess.run(["cmd", arg], capture_output=True, text=True, timeout=5)` (list form prevents shell injection), `shutil.disk_usage`, `free -m`, and structured exit codes (`0` = OK, `1` = script/config error, `2` = health alert). Completed algorithms #1 (Two Sum, $O(n)$ hash map) and #2 (Valid Parentheses, $O(n)$ stack). Notes: [cheatsheet.md](cheatsheet.md#python-ops-toolkit-path-json-argparse-and-subprocess-days-3637).

## Day 38 — Nginx 502 double-fault drill, `health_check.py`, algorithm #3

**Warm-up (closed book):** 4.5/5. `git diff --staged` and `len(set(ips))` right 3 times in a row (graduated!). `tar -xzf -C` and `du -sh /var/* 2>/dev/null | sort -h` right 1st time. Half mark on exit code `1` vs `2`.

**Drill:** `curl` on Nginx port `8088` returned `502 Bad Gateway`. Two stacked faults: `ops-backend` service was stopped, and Nginx `proxy_pass` pointed to port `9002` while the backend listened on `9001`. Key lessons: `daemon-reload` is only for systemd `.service` edits (Nginx config needs `sudo nginx -t && sudo systemctl reload nginx`), `grep -Rn` (uppercase `-R`) is required to follow symlinks in `/etc/nginx/sites-enabled/`, and how to reverse-lookup an unknown systemd service name. [A.22](handbook/appendix-a-troubleshooting.md#a22-502-bad-gateway-on-port-8088-stopped-backend-and-wrong-proxy_pass-port).

**`health_check.py` & algorithm #3:** Built `health_check.py` incrementally in `~/ops-toolkit`: HTTP probes with `requests` + `timeout` (prevents hanging) + status policy (2xx/3xx OK, 4xx no retry, 5xx/timeout exponential backoff with retry logs on `sys.stderr` so `--json` on `stdout` stays clean), TCP probes with `socket.create_connection` + `with` + `time.monotonic()`, `targets.json` via `argparse`, and `0/1/2` exit codes (all 3 checks passed). Completed algorithm #3 (Group Anagrams using `"".join(sorted(word))`). Notes: [cheatsheet.md](cheatsheet.md#http-retries-tcp-checks-and-stderr-separation-day-38).

## Day 39 — AI script review, `re` regex, `log_analyzer.py` with read-only allowlist, algorithm #4

**Warm-up (closed book):** 2.5/5. Right: `502`/`404`/`Connection refused` + first check `ss -tlnp`; `tar -xzf -C` (2nd in a row). Missed: `daemon-reload` vs `reload nginx` and `systemctl <action> <service>` word order, `2>dev/null` missing leading `/`, `usermod -aG`. Completed AI script review #1 (`rm -rf $LOG_DIR/*.log` — empty `$1` check, quoting `"$LOG_DIR"`, drop `-r`).

**`re` & `log_analyzer.py` (v1 → v3 in `~/ops-toolkit`):** Learned regex building blocks (`r"..."`, `\d`, `\.`, `.*`, `$`, `\w+` vs `\S+`, `[\d.]+`, named groups `(?P<name>...)`, `re.compile()`). Built `log_analyzer.py` incrementally: `parse_line()` with `int(status)` and `None` skip, `analyze_log()` using `Counter` for total/skipped/5xx count & rate (zero-division guard)/top IPs/top 5xx paths, plus `argparse` and a **read-only path allowlist** (`Path.resolve()` + `is_relative_to()`) blocking `/etc/passwd` with `stderr` + exit `1`.

**Algorithm #4:** Longest Substring Without Repeating Characters (LeetCode 3) — $O(n)$ sliding window with `set` + `while ch in window:` (`left` never resets to 0; fixed missing `def`, `ans = 0`, and `window.remove(s[left])`). Notes: [cheatsheet.md](cheatsheet.md#regex-read-only-path-allowlist-and-ai-script-review-day-39).

## Day 40 — `pytest`, `logging`, and algorithm #5

**Warm-up (first 15-question closed-book set):** 8.5/15. `tar -xzf -C` and `~/.ssh` `700`/`600` right 3 times in a row (both graduated from ⭐). `usermod -aG`, `du -sh /var/* 2>/dev/null | sort -h`, and `sed -i` right (1st time).

**`pytest` & `logging` (in `~/ops-toolkit`):** Installed `pytest` in `.venv` and hand-wrote `tests/test_log_analyzer.py` (`parse_line` cases + `tmp_path` fixtures for `analyze_log`). Reviewed AI-generated edge-case tests and caught a wrong exit-code assertion (`returncode == 0` should be `1` on blocked path traversal; 6 passed). Wired `logging` into `log_analyzer.py` (timestamps, log levels, defaults to `stderr` so `stdout` JSON stays clean).

**Algorithm #5:** Merge Intervals (LeetCode 56) — sort by left endpoint (`intervals.sort(key=lambda x: x[0])`), merge overlapping intervals in $O(n \log n)$. Notes: [cheatsheet.md](cheatsheet.md#pytest-logging-and-github-repo-launch-days-4042).

## Day 41 — `ops-toolkit` polish and GitHub launch

Added `.gitignore` and `pip freeze > requirements.txt`, ran end-to-end checks on all three CLI scripts plus `pytest` (`6 passed`), and walked through every line of `sys_check.py`, `health_check.py`, and `log_analyzer.py` — caught and fixed a real logic bug in `sys_check.py` where `elif` between disk and memory checks would hide memory alerts whenever disk also alerted (changed to independent `if`). Wrote a bilingual `README.md`, set up a GitHub SSH key on `ubuntu-lab`, and pushed my first portfolio repo: [Yti-ce/ops-toolkit](https://github.com/Yti-ce/ops-toolkit) (10 clean files, working tree clean).

## Day 42 — CN-W1 review, mock interview Q&A, 7-day algorithm review

**Warm-up (15 questions):** 9/15. `du -sh /var/* 2>/dev/null | sort -h` and `sed -i 's/http/https/g'` right 2nd time in a row; `ss -tlnp | grep :80`, `:q!`, and DNS `A`/`CNAME`/`MX` right (1st time). Still drilling `subprocess.run`, HTTP `401`/`403`/`502`/`504`, `> f.log 2>&1`, and `sudo` on `nginx`/`usermod`.

**Milestone verification:** Completed 4 interviewer-style follow-up questions on `ops-toolkit` (path traversal `Path.resolve()`/`is_relative_to()` vs `subprocess` injection defense, `0`/`1`/`2` exit codes and `stderr` separation, hanging cron risk without `timeout`, and `pytest` regression checks) plus 90-second CN/EN project pitches.

**First 7-day algorithm review (#1–#5):** Closed-book approach/complexity recall plus hand-coding bug drills: #1 Two Sum (100% first try), #2 Valid Parentheses (`not stack`), #3 Group Anagrams (`"".join`), #4 Longest Substring (`set` $O(1)$, `enumerate`), #5 Merge Intervals (`merged[-1]` vs `intervals[-1]`). Notes: [cheatsheet.md](cheatsheet.md#pytest-logging-and-github-repo-launch-days-4042).

## Server Setup Handbook

Phase 1 milestone, written chapter by chapter: [handbook/](handbook/README.md). **Tested on Day 28 by rebuilding the server on a fresh VM from the handbook alone** ([Appendix C](handbook/appendix-c-rebuild-test.md)). Every topic from Day 1 on has a chapter; the handbook's "Find by day" table maps each day to its section.

How the files fit together:

| File | Use it for |
|---|---|
| [handbook/](handbook/README.md) | step-by-step setup, organised by topic (the milestone) |
| [cheatsheet.md](cheatsheet.md) | one-line lookup of a command |
| [permissions-guide.md](permissions-guide.md) | permissions explained in depth (Chinese) |
| [permissions-lab.md](permissions-lab.md) | Day 3 raw lab record |
| this README | daily log, quiz results, troubleshooting log |

## Troubleshooting log

| Symptom | Root cause | Fix |
|---|---|---|
| Installer failed at "installing kernel" (1st attempt) | Host `C:` drive nearly full; VM disk and `.vmem` file could not grow | Rebuilt the VM on `E:` |
| `ens33` showed "autoconfiguration failed" | VMware NAT/DHCP service on the host not serving DHCP | Checked VMware DHCP/NAT services and VMnet8 settings |
| Installer failed again at "installing kernel" | Guest network unreliable during install, so package download failed | Installed **offline** (network disabled), configured networking afterwards with netplan |
| `tree /srv` → `dev [error opening dir]` | `/srv/dev` is `770`; `admin123` is not owner or in group `dev` | Expected; use `sudo` or add user to `dev` |
| After `apt remove tree`, `tree` → `/usr/bin/tree: No such file or directory` | bash cached the old command path | Expected; `hash -r` clears the cache |
| `touch -n 3 /var/log/syslog` → `unexpected argument '-n'` | Typed `touch` instead of `tail` | Check the command name first when an option is rejected |
| `echo /etc/passwd \| grep bash > f` gave an empty file | `echo` prints the text "/etc/passwd", not the file | Use `cat /etc/passwd \| grep bash` |
| vim showed `-- VISUAL --` unexpectedly | Mouse click inside vim (mouse support on by default) | `Esc`; added `set mouse=` to `~/.vimrc` |
| File got an extra `i` line in vim | Pressed `i` while already in Insert mode | `Esc` to Normal mode, `dd` on that line, `:wq` |
| Stray empty file `/quiz` owned by root | Ran `sudo touch /quiz` meaning `~/quiz`; leading `/` = top of the disk, and `sudo` let it write there | `sudo rm /quiz`; read the path before any `sudo` command |
| Boot showed `PXE-E53` / "Operating System not found" | Disk had no completed install, and the installer had ejected the virtual CD | Reconnected the CD/DVD in VMware and reset the VM |
| `ssh admin@123 192.168.207.255` → `connect to host 0.0.0.123` | `@` belongs to the user name (`admin123`); `.255` is the broadcast address | `ssh admin123@<vm-ip>`, no space |
| `touch quiz..txt` created a second file | Typo (two dots) | Read the command before Enter; `rm quiz..txt` |
| `sudo chmod 755 timestamp.sh` → `No such file or directory` | Relative path from `~`; the file is in `/usr/local/bin` | Use the absolute path |
| Custom service `failed (Result: start-limit-hit)`, `status=0/SUCCESS` after 24 ms | `while ture` typo: the loop never ran, script exited at once, `Restart=always` retried 5× | Fixed to `true`, `systemctl restart` |
| SSH timed out after `sudo reboot` | DHCP gave the VM a new IP (`.129` → `.130`) | Read the IP on the VM console login screen; static IP in Chapter 9 |
| `dir=cat /var/log` → `/var/log: Is a directory`, `$dir` empty | A space ends the value; bash ran `/var/log` as a command | `dir=/var/log`; check with `echo "$dir"` |
| `checkdir.sh /nothing` said "is a directory" | `[ -d"$1" ]`: missing space, so `[ ]` only tested "non-empty" | `[ -d "$1" ]` |
| `backup.sh` with no argument printed "Backup created", exit 0 | No input check; `$?` came from the final `echo` | `-z` / `! -d` guards with `exit 1` |
| `rename.sh` said an existing directory "is not a directory" | `[ ! -d "dir" ]`: missing `$` | `"$dir"`; always test the success case |
| `~/scirpts/disk_alert.sh` → exit 127 | Typo in the path | 127 = command not found: check spelling |
| `chmod 770 /srv/ops` → `Operation not permitted` | After `chown root:ops` I was no longer the owner | `sudo chmod` |
| `sudo systemctl restart nginx` → `Job for nginx.service failed` | Missing `;` in `sites-available/default` (on purpose) | `journalctl -u nginx` → `[emerg] ... :23`; fix, `sudo nginx -t`, restart |
| nginx `bind() to 0.0.0.0:80 failed (98: Address already in use)` | Another program (python3) held port 80 (on purpose) | `sudo ss -tlnp \| grep :80`, `sudo kill <PID>`, start nginx |
| `timestamp.service` `status=203/EXEC`, `Permission denied` | Script lost its `x` bit (on purpose) | `sudo chmod 755 /usr/local/bin/timestamp.sh` |
| `journalctl -u /usr/local/bin/timestamp.sh` → `-- No entries --` | `-u` takes the service name | `journalctl -u timestamp` |
| `log_report.sh: line 4: wc-l: command not found` | Missing space | `wc -l` |
| 32 × 404 and only 102 × 200 instead of 31 / 101+ | Browser also asked for `/favicon.ico`; refreshes returned `304` | Expected; read the log, not the guess |
| `/bin/sh: 1: /home/admin123/scripts/bcakup.sh: not found` in cron.log | Typo in the crontab line | `backup.sh` |
| 108 backup archives after 3 days | `*/2` test schedule never switched to daily | `0 2 * * *`; `ls` the pattern, then `rm` |
| cron job `echo "$(date +%F) test"` wrote nothing at all | `%` = newline in crontab: command cut, redirection lost, output discarded (no MTA) | `\%`, or keep `%` inside scripts |
| nginx `unexpected "}" in /etc/nginx/conf.d/test.conf:1` | Missing `;` after `listen 8080` (on purpose) | `sudo nano` the file, `sudo nginx -t`, restart |
| Disk 97% full | 17 GB hidden file `/var/tmp/.cache_data` (on purpose); `du dir/*` skipped it | `du -sh` level by level, `ls -lah`, `rm` |
| tom: `Permission denied` in `/srv/ops` | Directory group changed to `root` (on purpose); first fixes used `dev`, then tom's private group | `sudo chown :ops /srv/ops`, test tom **and** jerry |
| cron job never wrote `hello.log` | Script had no `x` bit; error discarded (`No MTA installed`) | `chmod +x`; add `>> log 2>&1` to every cron line |
| New VM: `PXE-M0F` / `Operating System not found` on first boot | "Install the OS later" left the virtual CD empty | VM → Settings → CD/DVD → ISO file, *Connect at power on* |
| Installer mirror `my.archive.ubuntu.com:80 ... Connection refused` | That mirror had nothing listening on 80 | Mirror `http://archive.ubuntu.com/ubuntu/` |
| `ssh admin123@192.168.207.60` asked for a password after copying the key | Ran it inside the VM (prompt `admin123@rebuild`), which has no private key | Run from Windows (`PS C:\Users\HP>`) |
| `hp@rebuild-lab: Permission denied (publickey)` | Used the hosts name; no `User` → Windows user name sent | `ssh rebuild` (alias with `User admin123`) |
| PowerShell `curl -I` asked for `Uri:` | `curl` is `Invoke-WebRequest` in PowerShell | `curl.exe -I` |
| `ssh rebuild "sudo ufw status"` → `sudo: A terminal is required` | No terminal for the password | `ssh -t` |
| `dig` → `127.0.0.53#53: connection refused` (drill) | `systemd-resolved` stopped | `ss -ulnp`, `systemctl start systemd-resolved` |
| `usermod: group 'sshuers' does not exist` | Typo | `sshusers`; check `id` before `AllowGroups` |

## Key concepts learned

- **Kernel vs. distribution vs. shell**: the kernel manages hardware; a distribution packages the kernel with tools and a package manager (`apt` on Ubuntu); the shell (`bash`) interprets commands.
- **LVM**: adds a logical-volume layer so filesystems can be resized later.
- **DHCP on NAT**: VMware runs a small DHCP server and NAT service on the host for VMnet8.
- **BIOS boot order**: disk → CD → network (PXE). If all fail you get "Operating System not found".
- **SSH host keys**: protect against man-in-the-middle attacks; a changed fingerprint triggers a warning.
