# Enterprise Network Homelab
Configuring and securing an enterprise network using VMware and Cisco CML

# The Brief
Inspired by real problems in enterprise networks, I have chosen to create and secure a virtual network using VMware and Cisco CML to have access to Cisco Switches and IOS. I initially created a flat /24 network with no security, this enables attackers to easily port scan the network and interact with critical services running on open ports, such as IP Camera login screens. The network was then subnetted using VLSM and VLANs were implemented alongside ACLs to ensure the 'guest' network where attackers are likely to reside is unable to access critical infrastructure.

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

# Network Topology (Stage 3: New Switch added (iosvl2-0) to better mimic real enterprise networks)
<img width="940" height="713" alt="image" src="https://github.com/user-attachments/assets/78ed3489-b467-4a21-b042-62ffaf83040e" />

### Note: E0/3 to G0/0 now acts as a TRUNK port and G0/1 on iosvl2-0 acts as the access port in VLAN 10.

## NMAP SCAN RESULTS (SOURCE GUEST NETWORK VIA DEBIAN LINUX)

```
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-26 22:48 -0500
Unable to determine any DNS servers. . Falling back to --system-dns. Specify valid servers with --dns-servers
Nmap scan report for CAM01 (10.10.10.129)
Host is up (0.0017s latency).

PORT    STATE    SERVICE
22/tcp  filtered ssh
443/tcp filtered https

Nmap scan report for CAM02 (10.10.10.130)
Host is up (0.0018s latency).

PORT    STATE    SERVICE
22/tcp  filtered ssh
443/tcp filtered https

Nmap scan report for PC01 (10.10.10.145)
Host is up.

PORT    STATE    SERVICE
22/tcp  filtered ssh
443/tcp filtered https

Nmap scan report for PRINTER01 (10.10.10.153)
Host is up (0.0026s latency).

PORT    STATE    SERVICE
22/tcp  filtered ssh
443/tcp closed   https

Nmap done: 4 IP addresses (4 hosts up) scanned in 1.28 seconds
```
### Note: As seen in the Stage 2 plan I outlined that the PRINTER01 device should have its Port 22 inaccessible from GUEST VLAN 10 but still have its IP accessible for regular use.
### Note: Host names here have been added by hand for clarity, and I forgot to run netcat on 443 so its state is shown as closed whereas in the real world this would be open/filtered in order for admins to access its Web UI panel
```
┌──(kali㉿kali)-[~]
└─$ ping -c 3 10.10.10.153
PING 10.10.10.153 (10.10.10.153) 56(84) bytes of data.
64 bytes from 10.10.10.153: icmp_seq=1 ttl=63 time=2.02 ms
64 bytes from 10.10.10.153: icmp_seq=2 ttl=63 time=2.29 ms
64 bytes from 10.10.10.153: icmp_seq=3 ttl=63 time=1.89 ms

--- 10.10.10.153 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 1.885/2.064/2.287/0.166 ms
```
### Note: CAMS and ADMIN are still inaccessible with this configuration which is exactly to plan!
```
┌──(kali㉿kali)-[~]
└─$ ping -c 3 10.10.10.129
PING 10.10.10.129 (10.10.10.129) 56(84) bytes of data.
From 10.10.10.126 icmp_seq=1 Packet filtered
From 10.10.10.126 icmp_seq=2 Packet filtered
From 10.10.10.126 icmp_seq=3 Packet filtered

--- 10.10.10.129 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2003ms
```
# Additional Images of Cisco SW1 IOS Config
<img width="940" height="381" alt="image" src="https://github.com/user-attachments/assets/d7d7ac69-80f1-405a-be34-c351a7a68185" />

<img width="938" height="483" alt="image" src="https://github.com/user-attachments/assets/72a5aa23-05bf-4051-997e-c6b3eb3f5a8a" />
