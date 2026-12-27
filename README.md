# Enterprise Network Homelab
Configuring and securing an enterprise network using VMware and Cisco CML

# The Brief
Inspired by real problems in enterprise networks, I have chosen to create and secure a virtual network using VMware and Cisco CML to have access to Cisco Switches and IOS. I initially created a flat /24 network with no security, this enables attackers to easily port scan the network and interact with critical services running on open ports, such as, IP Camera login screens. The network was then subnetted using VLSM and VLANs were implemented alongside ACLs to ensure the 'guest' network where attackers are likely to reside are unable to access critical infrastructure.

# Network Topology (Stage 1: Flat Network)
<img width="940" height="655" alt="image" src="https://github.com/user-attachments/assets/4970c1e4-0cc9-41e1-978f-a8be954684be" />

## NMAP SCAN RESULTS (SOURCE GUEST NETWORK VIA DEBIAN LINUX)
```
Nmap scan report for CAM01 (10.10.10.11)
Host is up (0.0020s latency).
Not shown: 998 closed tcp ports (reset)
PORT    STATE SERVICE
22/tcp  open  ssh
443/tcp open  https
MAC Address: 52:54:00:13:69:63 (QEMU virtual NIC)

Nmap scan report for CAM02 (10.10.10.12)
Host is up (0.0019s latency).
Not shown: 998 closed tcp ports (reset)
PORT    STATE SERVICE
22/tcp  open  ssh
443/tcp open  https
MAC Address: 52:54:00:6D:6F:2B (QEMU virtual NIC)

Nmap scan report for PRINTER01 (10.10.10.13)
Host is up (0.0021s latency).
Not shown: 998 closed tcp ports (reset)
PORT    STATE SERVICE
22/tcp  open  ssh
443/tcp open  https
MAC Address: 52:54:00:7F:3C:28 (QEMU virtual NIC)

Nmap scan report for PC01 (10.10.10.14)
Host is up (0.0022s latency).
Not shown: 999 closed tcp ports (reset)
PORT   STATE SERVICE
22/tcp open  ssh
MAC Address: 52:54:00:64:9A:A9 (QEMU virtual NIC)
```


# Network Topology (Stage 2: VLANs + VLSM + ACL Plans)
<img width="940" height="440" alt="image" src="https://github.com/user-attachments/assets/9460d49d-fcf2-479d-a39f-08cfd0f91a58" />

# Network Topology (Stage 3: New Switch added (SW2) to better mimic real enterprise networks)
E0/3 to G0/0 now acts as a TRUNK port and G0/1 on iosvl2-0 acts as the access port tagging guest traffic as VLAN 10.
<img width="940" height="713" alt="image" src="https://github.com/user-attachments/assets/78ed3489-b467-4a21-b042-62ffaf83040e" />

