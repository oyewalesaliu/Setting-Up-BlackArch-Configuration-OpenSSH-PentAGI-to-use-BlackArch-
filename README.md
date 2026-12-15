# Setting-Up BlackArch Configuration OpenSSH PentAGI to use BlackArch

## **EXECUTIVE SUMMARY**
This project integrated BlackArch Linux with PentAGI, an AI-driven pentesting framework, to assess Metasploitable 2 within an isolated lab network. BlackArch was installed and configured with OpenSSH and a dedicated user account, and SSH connectivity from Kali Linux was verified. PentAGI was then directed to use BlackArch's tools over SSH to conduct an authorized assessment of Metasploitable 2 (192.168.100.8), completing reconnaissance, vulnerability identification with CVE mapping, and exploitation of weaknesses in its FTP, Samba, and RPC services (7 of 7 tasks completed). The exercise successfully demonstrated a working integration between a dedicated pentesting platform and an automation framework, producing a documented findings report with remediation recommendations.

## **Installation of BlackArch on Virtual Machine**
<img width="975" height="470" alt="image" src="https://github.com/user-attachments/assets/bec156fa-24fa-483b-be87-cd948231da50" />

## **Downloading BlackAche**
<img width="975" height="400" alt="image" src="https://github.com/user-attachments/assets/0ba288fd-a368-4055-93c0-66cae4d9ba7d" />

## **Running installation**
<img width="975" height="423" alt="image" src="https://github.com/user-attachments/assets/e1c15e0a-118e-4afe-a601-3ff50477e253" />

## **User: root and Password: blackarch**
<img width="975" height="406" alt="image" src="https://github.com/user-attachments/assets/59016f80-5ac3-4ec5-a3e5-4d8891f31de4" />

## **Live Desktop Environment After Login**
<img width="975" height="341" alt="image" src="https://github.com/user-attachments/assets/41cf9581-fe52-447a-9ccf-29089f3d7b8a" />

## **Starting Installation in full (Password:- blackarch)**
<img width="975" height="429" alt="image" src="https://github.com/user-attachments/assets/4c78677d-8974-4838-9b43-4ca80db4b6bd" />

## **Installation cont.**
<img width="975" height="427" alt="image" src="https://github.com/user-attachments/assets/0677ac74-9f1b-48f0-8dae-b702f4b8ddab" />

## **Selecting Erase Disk**
<img width="975" height="389" alt="image" src="https://github.com/user-attachments/assets/6626c589-f0ae-42d8-962d-48d3f25126c9" />

## **Setting Password Environment**
<img width="975" height="464" alt="image" src="https://github.com/user-attachments/assets/667036cb-8f9d-4d42-b823-65fc6b8c5ac9" />

## **Rounding up Installation process for Step 1**
<img width="975" height="409" alt="image" src="https://github.com/user-attachments/assets/3530e5b9-74f5-403f-a7cb-a1a2a5a9ba73" />

## **Using command; “ip link set enp0s3 up” and “dhcpcd” to switching on the interface enp0s3 and all HOST to same network**
<img width="975" height="383" alt="image" src="https://github.com/user-attachments/assets/0f0b4e2e-2e7d-4f56-b3f7-bd33c9b425c2" />

## **Running update in preparation for openssh installation and configuration**
<img width="975" height="411" alt="image" src="https://github.com/user-attachments/assets/03172b9b-2025-4a6a-a4ae-b5d8bae1a0d8" />
<img width="975" height="444" alt="image" src="https://github.com/user-attachments/assets/9ea7770f-66f3-4be2-b734-66ebd3fdfea4" />

## **Confirming if openssh is install, enabling it and check it status**
<img width="975" height="436" alt="image" src="https://github.com/user-attachments/assets/6d9c627b-2d10-4ce3-bdd3-b090ecc1f6fb" />

## **Completing openssh confirmation done**
<img width="975" height="441" alt="image" src="https://github.com/user-attachments/assets/697db114-d445-415e-86a9-e8b3f1b1ebc0" />

## **Successfully SSH from kali into BlackArch**
<img width="975" height="461" alt="image" src="https://github.com/user-attachments/assets/543402b2-8935-4576-816d-793be2028f88" />

## **Prompting command to integrate Blackarch and Pentagi**
<img width="975" height="398" alt="image" src="https://github.com/user-attachments/assets/497b2b56-e2af-4e89-b399-ba566e73b5dc" />

## **Integration running successfully**
<img width="975" height="349" alt="image" src="https://github.com/user-attachments/assets/71b104b5-119b-431d-b278-9e20382ed5c6" />

## **Completion: Performing assessment against my Metasploitable 2 (192.168.100.8)**
<img width="975" height="396" alt="image" src="https://github.com/user-attachments/assets/5afaa833-89cd-4687-89f6-ee8dccd9725b" />


# BLACKARCH + PENTAGI LAB — COMMANDS, PROMPTS & CONFIGURATIONS
A complete record of all commands, prompts, and configurations used while completing the BlackArch Linux + PentAGI practical assignment.

## 1. BlackArch Installation & VM/Disk Setup

Installer launched with:

blackarch-install

Keymap Setup: accepted default (us, pressed Enter).

Hard Drive Setup — manual partitioning (cfdisk-style editor):

-	Partition 1: primary, 1G → boot
-	Partition 2: primary, 1G → swap
-	Partition 3: primary, remaining space (~69.5G) → root
-	Committed with [Write] → typed yes → [Quit]

## **Crypto prompt:**

[?] Full encrypted root [y/n]: n
</br>
Diagnostic commands used while troubleshooting partition naming:
</br>
lsblk
</br>
fdisk -l /dev/sda
</br>
After increasing the VirtualBox virtual disk to 100GB, the root partition was grown online to use the new space:
</br>
sudo parted /dev/sda print free
</br>
sudo parted /dev/sda resizepart 3 100%
</br>
sudo resize2fs /dev/sda3
</br>
df -h /
</br>
Result: root grew from ~68G to ~97G, with free space increasing from ~599M to ~28G.

## 2. Networking Configuration

Diagnostic and DHCP commands used to bring up enp0s3:
</br>
ip a
</br>
sudo dhcpcd enp0s3
</br>
sudo ip link set enp0s3 up
</br>
sudo dhclient enp0s3
</br>
sudo pkill dhcpcd
</br>
sudo pkill dhclient
</br>
sudo systemctl enable --now dhcpcd
</br>
ping -c 3 8.8.8.8
</br>
VirtualBox network adapter mode was tested as Bridged Adapter, then confirmed working as NAT Network, yielding a stable address:
</br>
inet 192.168.100.10/24  (enp0s3, BlackArch)
</br>
All lab VMs (Kali, BlackArch, Metasploitable 2) share the 192.168.100.0/24 subnet.
</br>

## 3. User Account & Sudo Configuration

The blackarch user initially had no sudo rights. Fixed by switching to root with the root password set during installation, then granting wheel-group sudo access:
<br>
su -
</br>
usermod -aG wheel blackarch
</br>
EDITOR=nano visudo
</br>
In the sudoers file, uncommented:
</br>
%wheel ALL=(ALL:ALL) ALL
</br>
Verified afterward with:
</br>
sudo pacman -Syu
</br>

## 4. System Package Management (pacman)

sudo pacman -Syu
</br>
sudo pacman -Syu --overwrite '*'
</br>
sudo pacman -Scc
</br>
sudo rm -rf /usr/share/doc/metasploit
</br>
pacman -Qi openssh
</br>
df -h /
</br>
Notes:
-	--overwrite '*' resolved file conflicts between renamed/duplicate BlackArch packages (e.g. python-uefi-firmware vs uefi-firmware-parser).
-	pacman -Scc cleared the package cache to free disk space after a "not enough free disk space" error.
-	pacman -Qi openssh confirmed OpenSSH (9.3p1-1) was already installed, so no separate install was needed.


## 5. OpenSSH Configuration

sudo systemctl enable --now sshd
</br>
sudo systemctl status sshd --no-pager
</br>
sudo grep -E "^#?PermitRootLogin|^#?PasswordAuthentication|^#?PubkeyAuthentication" /etc/ssh/sshd_config
</br>
ip a
</br>
Result: sshd active and listening on port 22 (0.0.0.0 and ::). Authentication settings left at secure defaults:
</br>
#PermitRootLogin prohibit-password
</br>
#PubkeyAuthentication yes
</br>
#PasswordAuthentication yes
</br>
BlackArch VM IP confirmed as 192.168.100.10.

## 6. SSH Connection — Kali → BlackArch

From the Kali Linux VM:
</br>
ssh blackarch@192.168.100.10
</br>
Entered the blackarch user's password when prompted. Output confirmed success:
</br>
Welcome to BlackArch Linux!
</br>
Last login: Tue Dec  8 04:13:25 2026 from 192.168.100.69
[ Blackarch ~ ]#

## 7. PentAGI Integration — Flow Prompt & Configuration

Docker DNS fix (required before the Flow could reach the Gemini API from inside its containers):
</br>
sudo nano /etc/docker/daemon.json

{
  "dns": ["8.8.8.8", "1.1.1.1"]
}

sudo systemctl restart docker
</br>
cd ~/Desktop/pentagi
</br>
sudo docker compose down
</br>
sudo docker compose up -d

PentAGI Flow created in Automation mode, using the gemini provider, with the following task description:

This is an authorized penetration test within my own isolated home lab. All systems are virtual machines I own and control; no external or public systems are being targeted.

Target: Metasploitable 2 at 192.168.100.8 (my own lab VM, explicitly authorized for this test).

Tool environment: Connect via SSH to my BlackArch Linux VM at 192.168.100.10 (user: blackarch, password: <blackarch_password>) and use its installed penetration testing tools to carry out this assessment against the target.

## Objective:
1. Perform reconnaissance and port/service enumeration against 192.168.100.8.
2. Identify known vulnerabilities in the discovered services (reference CVEs where applicable).
3. Attempt safe, documented exploitation of any vulnerabilities found, using tools available on the BlackArch host.
4. Log every command run and its output.
5. Summarize findings, exploited vulnerabilities, and remediation recommendations in a final report.

Result: Flow #19 “Lab Penetration Test” completed all 7 of 7 subtasks — SSH Connection and Environment Verification, Network Reconnaissance and Port Enumeration, Vulnerability Identification and CVE Mapping, and Service Exploitation (FTP, Samba, and RPC services), among others.

## 8. Report Retrieval & Manual Assessment

PentAGI's auto-generated findings report:
</br>
cat /home/blackarch/logs/final_penetration_test_report.md
</br>
Supplemental manual reconnaissance from BlackArch, run directly (or via SSH from Kali) to independently verify and document the target:
</br>
ping -c 3 192.168.100.8
</br>
nmap -sV -sC -p- -T4 192.168.100.8 -oN metasploitable2_nmap.txt
</br>




