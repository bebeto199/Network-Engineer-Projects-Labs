
Client: FinTech Startup (NovaPay Inc.)

Scenario: NovaPay experienced a rapid growth spurt, leading to a flat Network Layer 2 design where all corporate devices resided in a single broadcast domain. This caused severe network congestion due to broadcast storms and exposed sensitive Financial and HR records to unnecessary internal exposure.

Solution: Designed and implemented a segmented network infrastructure using Cisco IOS. Isolated operational traffic into distinct VLANs (Billing, HR, and Management), configured 802.1Q trunking over a single physical link (Router-on-a-Stick), and deployed automated IPv4 addressing using Cisco IOS DHCP server pools with pre-set reservation exclusions.


<img width="664" height="581" alt="image" src="https://github.com/user-attachments/assets/3672a5a7-c908-431b-bde2-d370ad9961d0" />



Step 1: Switch Base Setup, VLANs, and Access Ports

I create the functional broadcast domains, and assign host-facing ports to their designated networks. Security best practices mandate using an unused VLAN (VLAN 99) as the 802.1Q Native VLAN

<img width="717" height="484" alt="image" src="https://github.com/user-attachments/assets/1834ef85-d452-449d-afed-255857c8673c" />


Step 2: Configure Switch Trunk Port (802.1Q)
I configure the interface facing the router to aggregate and carry multi-VLAN frames tagged with 802.1Q headers


<img width="723" height="239" alt="image" src="https://github.com/user-attachments/assets/de6da522-dc20-4cea-bfff-35014328b53e" />

I use the command wr to save all the running config


Step 3: Router Subinterface Configuration (ROAS)
I bring up the physical interface on the router (R1) without an IP address. Create logical subinterfaces corresponding to each active VLAN ID, apply 802.1Q encapsulation, and assign default gateway IP addresses.

first assign a hostname to the router
Router> enable
Router# configure terminal
Router(config)# hostname R1-EDGE-01


R1-EDGE-01(config)# interface GigabitEthernet0/0/0

R1-EDGE-01(config-if)# no shutdown


R1-EDGE-01(config-if)# exit



R1-EDGE-01(config)# interface GigabitEthernet0/0/0.10

R1-EDGE-01(config-subif)# encapsulation dot1Q 10


R1-EDGE-01(config-subif)# ip address 192.168.10.1 255.255.255.0

R1-EDGE-01(config-subif)# exit


R1-EDGE-01(config)# interface GigabitEthernet0/0/0.20

R1-EDGE-01(config-subif)# encapsulation dot1Q 20

R1-EDGE-01(config-subif)# ip address 192.168.20.1 255.255.255.0

R1-EDGE-01(config-subif)# exit


R1-EDGE-01(config)# interface GigabitEthernet0/0/0.99

R1-EDGE-01(config-subif)# encapsulation dot1Q 99 native

R1-EDGE-01(config-subif)# exit

<img width="686" height="170" alt="image" src="https://github.com/user-attachments/assets/287524fe-7ceb-4a26-89d0-2d2958a6813c" />



Step 4: Router DHCP Service Setup
I configure Cisco IOS DHCP pools to automate client IP addressing. Reserve .1 through .9 for static infrastructure (gateways, printers, servers) using IP exclusions.


I also, Exclude Reserved Infrastructure IP Addresses
R1-EDGE-01(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.9

R1-EDGE-01(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.9



R1-EDGE-01(config)# ip dhcp pool BILLING_POOL

R1-EDGE-01(config-dhcp)# network 192.168.10.0 255.255.255.0

R1-EDGE-01(config-dhcp)# default-router 192.168.10.1

R1-EDGE-01(config-dhcp)# dns-server 1.1.1.1

R1-EDGE-01(config-dhcp)# exit


R1-EDGE-01(config)# ip dhcp pool HR_POOL

R1-EDGE-01(config-dhcp)# network 192.168.20.0 255.255.255.0

R1-EDGE-01(config-dhcp)# default-router 192.168.20.1

R1-EDGE-01(config-dhcp)# dns-server 1.1.1.1

R1-EDGE-01(config-dhcp)# end

<img width="807" height="404" alt="image" src="https://github.com/user-attachments/assets/eb6e1564-9486-46dc-a333-f65ebaa5fcc9" />

Verification & Troubleshooting Commands

Switch configuration and Trunking Port config 

SW-CORE-01# show vlan brief

<img width="975" height="396" alt="image" src="https://github.com/user-attachments/assets/83ff0542-eb65-404e-b6b1-b3caf1f4130b" />

SW-CORE-01# show interfaces trunk

<img width="975" height="414" alt="image" src="https://github.com/user-attachments/assets/e7699b5c-45bc-415a-acf4-54afd45e60eb" />

Verify Router Subinterface & Routing Status

R1-EDGE-01# show ip interface brief

<img width="975" height="273" alt="image" src="https://github.com/user-attachments/assets/c4e93a3a-c93b-4a96-8143-c74efe03cbbf" />

Both g0/0.10 and g0/0.20 are UP/UP


R1-EDGE-01# show ip route


<img width="975" height="472" alt="image" src="https://github.com/user-attachments/assets/4e4bee61-98d9-4e21-96dd-a8dcc2dab8a4" />

The Network 192.168.10.0/24 is connected to the int g0/0.10 and 192.168.20.0/24 to g0/0.20

3. Verify DHCP Leases
   
#Show ip dhcp binding command failed

To fix this

I did Ipconfig /release and ipconfig /renew on each PCs to get the assigned IP by DHCP server


<img width="975" height="1252" alt="image" src="https://github.com/user-attachments/assets/fa8dd482-3f7d-4933-9fb2-f3f5da30dc87" />


4. End-to-End Inter-VLAN Ping Test
   
C:\> ping 192.168.10.1    # Local Gateway Check

C:\> ping 192.168.20.1    # Cross-VLAN Gateway Check

C:\> ping 192.168.20.10   # End-to-End Inter-VLAN Routing Check


<img width="631" height="1350" alt="image" src="https://github.com/user-attachments/assets/f51cdca3-3e0a-4a50-ac6d-b5ce724b76c5" />


