Once I had all my home network devices installed and ready to go, I had to build a routing table with separate networks to process all the internal/external traffic. For this lab I used the 1.0,2.0,3.0, & 4.0 networks. I started by enabling a Windows feature called Windows Routing on my Windows 11 labtop using the Set-NetIPInterface -Forwarding Enabled command. Next I added a persistent route from my Proxmox web management IP 192.168.1.250 to the 192.168.3.0(Win Server 2025) network using the route add command on administrator powershell. This tells my labtop to use proxmox as the next-hop router for the Alpha6 subnet. Which I need for Remote Desktop along with internet services.

To bypass the private network traffic I configured a SODOLA Managed Switch with VLAN 20 for my Proxmox mini pc. On the proxmox hypervisor itself I than created two more VLAN's for each of my servers.

<img width="1069" height="162" alt="image" src="https://github.com/user-attachments/assets/07e38cc9-16e4-47bb-a4bb-4be783816b56" />
Verification output of the route print command.

Once the Proxmox Hypervisor OS, Kali, and Windows Server where installed, the next step was to configure the stateful firewall using the apt update commands to install iptables, iptables-persistent, and netfilter-persistent. This allowed me to run the necessary commands to build my Proxmox Routing Table. The stateful firewall needs to be configured with ipv4 forwarding, virtual bridges, Firewall exceptiongs, and NAT masquerading. 

<img width="1563" height="729" alt="image" src="https://github.com/user-attachments/assets/faf71595-0585-4280-a5e2-d8489fb942d5" />

Windows Server 2025 and Kali Linux where configured as static routes, while Windows Server acts as my DNS for my homelab. In order to remote desktop into Kali I added a jump host routing configuration from my pc to Windows Server To Kali. That protects Kalis network on vmbr2. On my OmniBook i can log in to my Kali Server using Secure Shell: ssh -J root@192.168.1.250 david@192.168.4.250.

Finally I used Windows 11 powershell on my Hyper-V to establish communication via Network Address Translation, adding my AD-LAB-NAT Hyper-V windows 11 machines to pass traffic through the configured VLAN 20. On my Windows 11 Hyper-V VM I added a New-NetIPAddress of 192.168.2.52 with a default gateway of 2.1 and set the DNS Server to 192.168.3.254.
