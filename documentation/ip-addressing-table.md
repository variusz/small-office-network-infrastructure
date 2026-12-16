# IP Addressing Plan

### Network Overview
The network is divided into three logical VLANs to separate devices according to their purpose.

|VLAN ID|VLAN Name|Network Address|Subnet Mask|Default Gateway|
|---|---|---|---|---|
|10|ADMIN|192.168.10.0/24|255.255.255.0|192.168.10.1|
|20|STAFF|192.168.20.0/24|255.255.255.0|192.168.20.1|
|30|GUEST|192.168.30.0/24|255.255.255.0|192.168.30.1|

### Device Addressing

|Device|VLAN|IP Address|Address Assignment|
|---|---|---|---|
|R1 – ADMIN Gateway|10|192.168.10.1|Static|
|R1 – STAFF Gateway|20|192.168.20.1|Static|
|R1 – GUEST Gateway|30|192.168.30.1|Static|
|Server|10|192.168.10.10|Static|
|PC0|10|DHCP|Dynamic|
|PC1|20|DHCP|Dynamic|
|PC2|20|DHCP|Dynamic|
|PC3|30|DHCP|Dynamic|

### DHCP Configuration

DHCP services are configured on router R1.

The following address ranges are excluded from dynamic allocation:

- VLAN 10: 192.168.10.1 – 192.168.10.20
    
- VLAN 20: 192.168.20.1 – 192.168.20.20
    
- VLAN 30: 192.168.30.1 – 192.168.30.20
    

Each VLAN receives its own IP configuration, including a default gateway and DNS server.

### DNS Configuration

The internal DNS service runs on the Server device.

|DNS Record|IP Address|
|---|---|
|server.company.local|192.168.10.10|

### Network Segmentation

- VLAN 10 – ADMIN: administrative devices and server.
    
- VLAN 20 – STAFF: employee workstations.
    
- VLAN 30 – GUEST: guest network with restricted access to internal resources.
    

Inter-VLAN routing is provided by router R1 using Router-on-a-Stick.