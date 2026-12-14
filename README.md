# wazuh-soc-lab
Home SOC lab on an Apple M4 Mac mini: Wazuh SIEM (manager, indexer, dashboard) on Ubuntu ARM64 monitoring a Kali Linux endpoint in UTM. Simulated brute-force and sudo privilege escalation, with detections mapped to MITRE ATT&amp;CK and PCI DSS.



# Building a Small SOC Lab with Wazuh on Apple Silicon

Dec 13, 2026 · @Christine

## Overview

I built a working SIEM lab on an Apple M4 Mac mini: a Wazuh 4.14 server collects and analyzes logs from a Kali Linux endpoint, and it detected my simulated brute-force and privilege escalation attacks, mapping them to MITRE ATT&CK and PCI DSS.

The goal was to practice the core SOC analyst workflow at home: deploy a SIEM, onboard endpoints, generate attack activity, and investigate the alerts. Running everything on Apple Silicon (ARM) added real-world troubleshooting, because many security tools and images assume x86.

**Skills demonstrated**

- SIEM deployment and agent onboarding (Wazuh manager, indexer, dashboard)
- Linux system administration (Ubuntu Server, Kali, LVM, systemd, networking)
- Virtualization on ARM with UTM/QEMU
- Attack simulation and alert triage mapped to MITRE ATT&CK
- Compliance mapping (PCI DSS) and CIS benchmark configuration assessment
- Structured troubleshooting with root-cause analysis

## Architecture

Three VMs share UTM's Shared Network on one Mac mini: Kali forwards its logs to the Wazuh server, and I review alerts from the Mac's browser.

&#91;embedded content: lab architecture · 3 VMs on one Mac mini\]

The Windows endpoint is planned; its agent will report to the same server.

## Build steps

The lab came together in six stages, all inside UTM using the QEMU engine with native ARM64 virtualization.

1. **Hypervisor:** installed UTM on the Mac mini (Apple M4, 16 GB RAM). Chose UTM over VMware Fusion and VirtualBox for its free, open-source ARM support.
2. **Kali Linux endpoint:** installed Kali 2026.3 from the ARM64 installer ISO (4 GB RAM, 4 cores, 64 GB disk). Updated with `sudo apt update && sudo apt full-upgrade -y` and cloned a clean copy as a restore point.
3. **Wazuh server OS:** installed Ubuntu Server 24.04.5 LTS ARM64 (6 GB RAM, 4 cores, 50 GB disk) with OpenSSH enabled. Chose 24.04 over 26.04 because it is the longest-supported release for the Wazuh installer.
4. **Disk:** extended the LVM volume to use the full disk:
   - `sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv`
   - `sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv`
5. **Wazuh all-in-one install (v4.14.11):** manager, indexer, Filebeat and dashboard on one host:
   - `curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh`
   - `sudo bash ./wazuh-install.sh -a -o`
6. **Agent onboarding:** deployed the Wazuh agent on Kali (Linux, DEB aarch64) from the dashboard's Deploy new agent wizard, pointed at `192.168.64.4`. The agent registered as `Kali (001)` and reported Active.

## Troubleshooting log

I resolved 11 issues during the build; most came from running x86-oriented tools and defaults on ARM.

| # | Component | Problem | Root cause | Fix |
| --- | --- | --- | --- | --- |
| 1 | Kali | Black screen after choosing the installer | On ARM, Kali's installer sends output to a serial console, not the display | Added a Serial device (Built-in Terminal) in UTM |
| 2 | Kali | "Storage device attachment is invalid" | Experimental Apple Virtualization engine | Rebuilt the VM on the QEMU engine |
| 3 | Kali | Rebooted into the installer every time | Installer ISO still attached | Removed the ISO drive after install |
| 4 | Splunk | Container setup failed: "effective uid is not 0" | Splunk Enterprise is x86-only; sudo fails under ARM emulation | Paused; plan is Splunk on the macOS host with a forwarder in Kali |
| 5 | Windows | No ARM build of Windows Server | Microsoft ships Windows Server for x64 only | Plan Windows 11 ARM as the Windows endpoint |
| 6 | Ubuntu | Install loop back to GRUB | Installer ISO still attached | Booted from next volume, then removed the ISO |
| 7 | Ubuntu | Lost track of working credentials after several attempts | Repeated installs; GRUB recovery hidden behind the serial console | Clean reinstall, credentials recorded immediately |
| 8 | Ubuntu | "Display output is not active" | Console output redirected to serial | Added a Serial device |
| 9 | Wazuh | Install script would not save | Working in `/home` without write permission | `cd ~` before downloading |
| 10 | Wazuh | Dashboard install failed and rolled back | LVM used only 23 of 50 GB, leaving 14 GB free | Extended the volume with `lvextend` and `resize2fs` |
| 11 | Wazuh | Ports 1515 and 55000 already in use | Leftover processes from the failed install | Rebooted, confirmed free ports with `ss -tlnp`, reinstalled with `-a -o` |

The lesson: read the installer log before retrying. The rollback summary hid the real causes, and `df -h` and `ss` found them in minutes.

## Detections

Wazuh logged 206 alerts for the Kali agent within 24 hours, including 6 authentication failures and 2 successes from my simulations; the highest rule level reached was 10.

**Simulated activity (lab VMs only)**

- Failed sudo attempts: `sudo -k`, then `sudo ls` with a wrong password three times
- Failed SSH logins: `ssh fakeuser@localhost` with wrong passwords, repeated 2–3 times

**What Wazuh detected**

| Activity | Wazuh alert | MITRE ATT&CK | Tactic |
| --- | --- | --- | --- |
| Repeated failed SSH logins | sshd authentication failed; multiple authentication failures | T1110 Brute Force, T1110.001 Password Guessing | Credential Access |
| SSH login attempts | sshd attempt to login | T1021.004 SSH | Lateral Movement |
| Failed sudo attempts | PAM / sudo authentication failure | T1548.003 Sudo and Sudo Caching | Privilege Escalation, Defense Evasion |
| Successful authentication | Authentication success | T1078 Valid Accounts | Initial Access, Persistence, Privilege Escalation, Defense Evasion |

**Compliance mapping:** Wazuh tagged the failed logins to PCI DSS 10.2.4 (invalid logical access attempts) and 10.2.5 (use of identification and authentication mechanisms).

**Configuration assessment:** most of the 206 alerts were SCA results from Wazuh's automatic CIS Distribution Independent Linux benchmark scan of Kali, tagged to PCI DSS 2.2.

*\[Screenshot: MITRE ATT&CK dashboard for Kali (001)\]*

*\[Screenshot: Threat Hunting dashboard for Kali (001)\]*

## Analyst takeaways

- **Failures followed by a success is the pattern that matters.** A burst of authentication failures and then a success from the same source suggests a brute-force attempt that worked. My data contains both, which is the sequence an analyst would escalate.
- **One event can map to several tactics.** Valid Accounts (T1078) appears under four tactics, because a legitimate login can mean initial access, persistence or escalation depending on context.
- **Most alerts are configuration findings, not attacks.** The SCA results outnumbered the attack alerts by far. Triage means filtering by rule level and group before reading individual events.
- **Detection and compliance overlap.** The same failed-login alerts satisfy PCI DSS logging requirements, which ties SOC monitoring to audit evidence.

## Next steps

- [ ] Add a Windows 11 ARM VM as the Windows endpoint and deploy its Wazuh agent
- [ ] Install Sysmon on Windows for process, network and registry telemetry
- [ ] Run a port scan from Kali against the Windows endpoint and review the alerts
- [ ] Test file integrity monitoring with ransomware-style file changes
- [ ] Review the CIS benchmark findings and remediate the top failed checks
- [ ] Run Wazuh vulnerability detection against both endpoints
- [ ] Revisit Splunk: Splunk Enterprise on the macOS host with a Universal Forwarder in Kali
