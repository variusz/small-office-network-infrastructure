# Network Testing and Verification

## 1. Connectivity Tests

|Test|Expected Result|Actual Result|
|---|---|---|
|PC3 → 192.168.30.1|Successful|Passed|
|PC3 → 192.168.10.10|Blocked by ACL|Passed|
|PC3 → 192.168.10.21|Blocked by ACL|Passed|
|PC3 → 192.168.20.21|Blocked by ACL|Passed|

## 2. DHCP Verification

DHCP configuration was tested on client devices in all three VLANs.

**Result:** DHCP address assignment was successful.

## 3. VLAN Verification

VLAN configuration was verified using:

```cisco
show vlan brief
```

**Result:** VLANs 10, 20 and 30 were created and access ports were assigned to the appropriate VLANs.

## 4. Trunk Verification

Trunk configuration was checked using:

```cisco
show interfaces trunk
```

**Result:** Pending verification.

## 5. ACL Verification

The extended access control list GUEST-FILTER was configured on router R1.

The ACL restricts traffic from VLAN 30 to internal ADMIN and STAFF networks while allowing DNS traffic to the internal DNS server.

**Result:** ICMP connectivity to restricted internal networks was blocked as expected.

## 6. Summary

The lab demonstrates basic network infrastructure configuration, VLAN segmentation, inter-VLAN routing, DHCP services, DNS configuration and access control using Cisco IOS.

The project was implemented and tested in Cisco Packet Tracer.