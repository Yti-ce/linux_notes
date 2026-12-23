# Server Setup Handbook

A step-by-step handbook for building and running a small Ubuntu server, written while doing every step on my own lab VM. Phase 1 milestone of my 26-week Cloud / Linux / Networking plan.

**Goal:** someone (including me, later) can rebuild the same server from zero using only this handbook.

## Lab

| Item | Value |
|---|---|
| Hypervisor | VMware Workstation, NAT network (VMnet8) |
| Guest | Ubuntu Server 26.04.1 LTS, 2 vCPU, 4 GB RAM, 30 GB disk |
| Hostname / user | `admin` / `admin123` |
| Network | `ens33` NAT `192.168.207.50/24` (static, Day 22); `ens37` host-only `192.168.50.10/24` |
| Access | `ssh admin123@ubuntu-lab` (Windows hosts → .207.50) or `ssh admin123@192.168.50.10` |
| Rebuild test (Day 28) | second VM `rebuild`, `192.168.207.60`, built from this handbook only → [Appendix C](appendix-c-rebuild-test.md) |

## Contents

| Chapter | Topic | Learned on | Status |
|---|---|---|---|
| [0](00-shell-basics.md) | Shell basics: filesystem layout, files, viewing text, redirection and pipes, vim and nano | Day 2, 5, 6 | ✅ |
| [1](01-environment.md) | Environment and initial setup: VM, SSH, hostname, apt, paths | Day 1, 2, 4 | ✅ Day 8 |
| [2](02-permissions.md) | Users, groups and permissions: `useradd`, `chmod`, `chown`, `umask`, shared directory | Day 3, 7, 11 | ✅ rebuilt Day 11 |
| [3](03-processes.md) | Process management: `ps`, `top`, `kill`, signals, high-CPU triage | Day 8 | ✅ Day 8 |
| [4](04-systemd.md) | Service management with systemd: nginx, custom unit, boot test | Day 9 | ✅ Day 9 |
| [5](05-scripts.md) | Ops scripts: bash basics, backup, batch rename, disk alert ([`scripts/`](scripts/)) | Day 10, 29 | ✅ Day 10; shellcheck Day 29 |
| [6](06-logs.md) | Logs and troubleshooting: `journalctl`, 3 failures on purpose, log analysis | Day 11–12 | ✅ Day 11–12 |
| [7](07-cron.md) | Scheduled jobs: `crontab`, time fields, PATH and `%` pitfalls | Day 13 | ✅ Day 13 |
| [8](08-networking.md) | Networking basics: TCP/IP and OSI layers, tcpdump, Wireshark, MAC vs IP, TTL; IP and subnets (8.2); routing and NAT, Packet Tracer lab (8.3); DHCP and ARP (8.4); DNS (8.5); ports and connections (8.6); HTTP and HTTPS (8.7); VLANs and trunks (8.8) | Day 15–21, 25 | ✅ Day 15–21, 25 |
| [9](09-network-config.md) | Network configuration: netplan static IP, host-only second NIC, routing table | Day 22 | ✅ Day 22 |
| [10](10-ssh-hardening.md) | SSH hardening: key login, `~/.ssh/config`, no password / root login, local port forwarding; How-To-Secure comparison, `AllowGroups` (10.8) | Day 23, 28, 29 | ✅ Day 23, 28, 29 |
| [11](11-firewall.md) | Firewall: ufw allow 22/80/443, nmap from Windows, iptables rules behind ufw, blocking 80 and troubleshooting; `ufw limit` for ssh (11.9) | Day 24, 28 | ✅ Day 24, 28 |
| [12](12-reverse-proxy.md) | nginx reverse proxy and load balancing: two Python backends, `upstream` round robin, `zone`, 502 drill ([`configs/nginx/lb-lab`](configs/nginx/lb-lab)) | Day 27 | ✅ Day 27 |
| [A](appendix-a-troubleshooting.md) | Troubleshooting record: symptom → first command; 5 Linux failures (A.1–A.5), 4 network failures (A.7–A.10); Part 2: bottom-up network checklist (A.12), wrong gateway (A.13); 502 behind a reverse proxy (A.15); local DNS resolver stopped (A.16); disk 100% full, hidden directory (A.17); cron job fails silently, missing `x` + root-owned log dir (A.18); ufw DENY on top again (A.19); sshd key login refused, `authorized_keys` mode 666 (A.20); `/tmp/ops-fault` 3-layer permissions (A.21); Nginx 8088 502 double fault (A.22) | Day 14, 25–38 | ✅ Day 14, 25–38 |
| [B](appendix-b-what-happens-url.md) | What happens when you type a URL: DNS → TCP → TLS → HTTP on one page | Day 21 | ✅ Day 21 |
| [C](appendix-c-rebuild-test.md) | Rebuild test: a second server built from this handbook only, 11 steps, 11 gaps found and fixed (#11 on Day 29) | Day 28, 29 | ✅ Day 28, 29 |

## Find by day

| Day | Topic | Where |
|---|---|---|
| 1 | Install Ubuntu Server, network, SSH | [1.1–1.4](01-environment.md#11-create-the-vm) |
| 2 | Filesystem layout, paths, file commands | [0.1–0.3](00-shell-basics.md#01-filesystem-layout-fhs--day-2), [1.7](01-environment.md#17-absolute-vs-relative-paths) |
| 3 | Users, groups, permissions | [Chapter 2](02-permissions.md) |
| 4 | Packages with apt | [1.6](01-environment.md#16-packages-with-apt) |
| 5 | Viewing text, redirection, pipes | [0.4–0.5](00-shell-basics.md#04-viewing-text--day-5) |
| 6 | vim and nano | [0.6](00-shell-basics.md#06-editing-files-vim-and-nano--day-6) |
| 7 | Week 1 quiz (17/20) | results in [README](../README.md#day-7--week-1-quiz); mistakes in [0.7](00-shell-basics.md#07-mistakes-i-made-days-27) and [2.8](02-permissions.md#28-mistakes-i-made-days-3-and-7) |
| 8 | Processes | [Chapter 3](03-processes.md) |
| 9 | systemd services | [Chapter 4](04-systemd.md) |
| 10 | Shell scripting, 3 ops scripts | [Chapter 5](05-scripts.md) |
| 11 | Permissions rebuild; `journalctl`, breaking and fixing nginx / timestamp | [2.9](02-permissions.md#29-rebuild-check-day-11), [6.1–6.5](06-logs.md) |
| 12 | grep / awk / sed, nginx access log analysis, `log_report.sh` | [6.6](06-logs.md#66-log-analysis-nginx-access-log-day-12) |
| 13 | cron: scheduled backup and disk check, breaking and fixing cron jobs | [Chapter 7](07-cron.md) |
| 14 | Week 2 quiz (6/20); 5 failure scenarios: config error, full disk, wrong group, port in use, cron | results in [README](../README.md#day-14--week-2-quiz-and-troubleshooting-drill); [Appendix A](appendix-a-troubleshooting.md) |
| 15 | TCP/IP and OSI layers; capture a ping with tcpdump, read it in Wireshark | [8.1](08-networking.md#81-layers-and-packet-capture) |
| 16 | IP addresses, prefix and mask, block-size method, 10 subnet questions | [8.2](08-networking.md#82-ip-addresses-and-subnets) |
| 17 | Routing table, default gateway, traceroute, NAT; two networks and a router in Packet Tracer | [8.3](08-networking.md#83-routing-and-nat) |
| 18 | ARP cache, DHCP (DORA, lease), router as DHCP server in Packet Tracer, running vs startup config | [8.4](08-networking.md#84-dhcp-and-arp) |
| 19 | DNS lookup chain, TTL, record types, `dig +trace` (and fixing it with `@8.8.8.8`), `/etc/hosts` | [8.5](08-networking.md#85-dns) |
| 20 | DNS review; Windows hosts → `ssh admin123@ubuntu-lab`; ports, `ss -tlnp`, TCP handshake and close, UDP | [8.5](08-networking.md#85-dns), [8.6](08-networking.md#86-ports-and-connections) |
| 21 | HTTP request/response, status codes, plain-text capture; self-signed cert, nginx on 443, `openssl s_client`, encrypted capture; one-page URL walk-through | [8.7](08-networking.md#87-http-and-https), [Appendix B](appendix-b-what-happens-url.md) |
| 22 | Day 21 review; netplan static IP `192.168.207.50`, `netplan try`, host-only NIC `ens37` `192.168.50.10`, two-NIC routing | [Chapter 9](09-network-config.md) |
| 23 | SSH keys (`ed25519`, `authorized_keys`, 700/600), `ssh lab` alias, `00-hardening.conf` (no passwords, no root), local port forward to nginx | [Chapter 10](10-ssh-hardening.md) |
| 24 | ufw default deny + allow 22/80/443, nmap `open`/`closed`/`filtered`, `iptables -L` (policy DROP, `dpt`), break 80 → inside-out troubleshooting → `[UFW BLOCK]` log | [Chapter 11](11-firewall.md) |
| 25 | Week 4 review: 4 drills broken by someone else — wrong IP in netplan, sshd typo (`Connection refused`), ufw rule order (first match wins), wrong Windows hosts entry; VLAN 10/20 and a trunk in Packet Tracer | [A.7–A.10](appendix-a-troubleshooting.md#a7-second-nic-unreachable-wrong-ip-in-netplan), [8.8](08-networking.md#88-vlans-and-trunks) |
| 26 | Network troubleshooting method: bottom-up checklist IP → gateway → outside IP → DNS → service, error words; drill: wrong gateway in netplan (`Destination Host Unreachable`) | [A.12–A.14](appendix-a-troubleshooting.md#part-2--network-troubleshooting-flow-day-26-2026-11-23) |
| 27 | Reverse proxy (two TCP connections, backend sees 127.0.0.1), round robin with `upstream`, per-worker counters and `zone`, client IP in access.log; drill: backends down → `502 Bad Gateway` → `error.log` → `ss` | [Chapter 12](12-reverse-proxy.md), [A.15](appendix-a-troubleshooting.md#a15-502-bad-gateway-backends-down) |
| 28 | Phase 1 quiz (12/20 + 12/25 extra); rebuilt the server on a new VM from the handbook only; DNS drill (stopped `systemd-resolved`, `ss -ulnp`); How-To-Secure comparison: `AllowGroups`, `MaxAuthTries`, `ufw limit` | [Appendix C](appendix-c-rebuild-test.md), [A.16](appendix-a-troubleshooting.md#a16-names-dont-resolve-local-dns-resolver-stopped), [10.8](10-ssh-hardening.md#108-compared-with-how-to-secure-a-linux-server-day-28), [11.9](11-firewall.md#119-rate-limit-ssh-compared-with-how-to-secure-a-linux-server-day-28) |
| 29 | Weak-spot review (9/15); drill: disk 100% full, found a hidden 20 GB file with `du` + `ls -a`; second ssh alias with `Add-Content`; shellcheck on the 4 scripts (SC2086, quote `"$var"`); Git basics: `init` → `add` → `commit`, `diff`, `log` | [A.17](appendix-a-troubleshooting.md#a17-disk-100-full-hidden-directory), [10.3](10-ssh-hardening.md#103-client-alias-sshconfig), [5 checklist](05-scripts.md), Git commands in [cheatsheet](../cheatsheet.md#git-basics-day-29) |
| 30 | Warm-up 2/7; drill: cron job wrote nothing — script had no `x`, log dir owned by root; reproduce as the crontab's user; Git branches, fast-forward vs merge commit, 3 merge conflicts, `merge --abort` | [A.18](appendix-a-troubleshooting.md#a18-cron-job-writes-nothing-missing-x-and-root-owned-log-directory), Git branches in [cheatsheet](../cheatsheet.md#git-branches-and-merge-conflicts-day-30) |
| 31 | Re-test 3/5; `.gitignore` (+ `git check-ignore -v`); drill: site times out from Windows, ufw DENY above ALLOW; GitHub SSH key on `rebuild`, `pull` = fetch + merge, first own PR (#30); Wireshark HTTP lab parts 1–2 (headers, 304) | [A.19](appendix-a-troubleshooting.md#a19-website-times-out-from-windows-again-deny-rule-on-top), [cheatsheet: remote and PR](../cheatsheet.md#remote-push-pull-and-pull-requests-day-31), [cheatsheet: HTTP in Wireshark](../cheatsheet.md#http-in-wireshark-day-31) |
| 32–33 | Warm-up 2/5; drill: `ssh lab` `Permission denied (publickey)` → `journalctl -u ssh` → `authorized_keys` `666` → `chmod 600`; switched apt mirror to `archive.ubuntu.com` and installed `python3-venv`; Python `venv`, types, `if/elif/else`, `for/while`, `def/return`, `try/except`; built `port_check.py` v1 (`socket`, `OSError`, `sys.exit`) | [A.20](appendix-a-troubleshooting.md#a20-ssh-key-login-refused-authorized_keys-mode-666), [cheatsheet: Python basics](../cheatsheet.md#python-basics-and-venv-days-3233) |
| 34–35 | Warm-up 2/5; `dict.get()`, `set`, list comprehensions, `collections.Counter`, `with open`, `line.split()`; generated 15 nginx requests and built `log_stats.py` v1; closed-book Python syntax quiz 4/5 (passed) | [cheatsheet: Python data structures](../cheatsheet.md#python-data-structures-files-and-counter-days-3435) |
| 36–37 | Warm-up 3.5/5 (`venv` graduated); drill: `/tmp/ops-fault` 3-layer permissions (dir `x`, script `x`, `chown -R`); built `sys_check.py` (`Path`, `json`, `argparse`, `subprocess` list form, `0/1/2` exit codes); algorithms #1–#2 | [A.21](appendix-a-troubleshooting.md#a21-permission-denied-in-tmpops-fault-missing-directory-x-script-x-and-chown--r), [cheatsheet: Python ops toolkit](../cheatsheet.md#python-ops-toolkit-path-json-argparse-and-subprocess-days-3637) |
| 38 | Warm-up 4.5/5 (`git diff --staged`, `len(set(ips))` graduated); drill: Nginx 8088 502 double fault (`ops-backend` stopped + `proxy_pass` 9002 vs 9001, `grep -Rn`, service reverse-lookup); built `health_check.py` (`requests`+backoff, `socket` TCP, `stderr`); algorithm #3 | [A.22](appendix-a-troubleshooting.md#a22-502-bad-gateway-on-port-8088-stopped-backend-and-wrong-proxy_pass-port), [cheatsheet: HTTP/TCP & stderr](../cheatsheet.md#http-retries-tcp-checks-and-stderr-separation-day-38) |
| 39 | Warm-up 2.5/5; AI script review #1 (`rm -rf` safety); regex `re` (`(?P<name>...)`, `re.compile`, `\S+`, `$`) + built `log_analyzer.py` v1–v3 with `Path.resolve()` read-only allowlist; algorithm #4 (sliding window) | [cheatsheet: Regex & allowlist](../cheatsheet.md#regex-read-only-path-allowlist-and-ai-script-review-day-39) |
| 40 | First 15-question warm-up 8.5/15 (`tar -xzf -C`, `~/.ssh 700/600` graduated); `pytest` + `tmp_path` + AI edge-case review (6 passed); `logging` on `stderr`; algorithm #5 (Merge Intervals) | [cheatsheet: pytest & logging](../cheatsheet.md#pytest-logging-and-github-repo-launch-days-4042) |
| 41 | `.gitignore`, `requirements.txt`, full walkthrough (fixed `sys_check.py` `elif` memory alert bug), bilingual `README.md`, pushed `Yti-ce/ops-toolkit` to GitHub | [README](../README.md#day-41--ops-toolkit-polish-and-github-launch) |
| 42 | Warm-up 9/15; `ops-toolkit` mock interview 4 Q&A + 90s CN/EN pitches; first 7-day closed-book algorithm review (#1–#5) | [README](../README.md#day-42--cn-w1-review-mock-interview-qa-7-day-algorithm-review) |

Quick lookup of single commands: [cheatsheet.md](../cheatsheet.md).
