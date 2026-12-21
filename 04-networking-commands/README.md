# Windows Networking Commands

## 1. Overview

Networking commands in Windows CMD help users check network connections, view IP addresses, troubleshoot network problems and understand communication between computers.

In this section, I have practised some commonly used Windows networking commands.

## 2. Commands and Their Uses

### 1. `ipconfig` – Display IP Configuration

**Use:** Displays the basic network information of the computer, including its IP address, subnet mask and default gateway.

**Command:**
```cmd
ipconfig
```
### Practical Screenshot

![IP Configuration](ip-configuration.png)

### 2. `ipconfig /all` – Display Detailed Network Information

**Use:** Displays detailed network information, including the MAC address, DNS servers, DHCP details and IP configuration.

**Command:**
```cmd
ipconfig /all
```
### Practical Screenshot

![Detailed Network Info](detailed-network-info.png)

### 3. `ping` – Check Network Connectivity

**Use:** Checks whether another computer or server can be reached over the network.

**Command:**
```cmd
ping google.com
```
### Practical Screenshot

![Connectivity Test](connectivity-test.png)

### 4. `tracert` – Trace Network Route

**Use:** Shows the path taken by network data to reach a destination and displays the network devices (hops) along the way.

**Command:**
```cmd
tracert google.com
```
### Practical Screenshot

![Network Route](network-route.png)

### 5. `nslookup` – Check DNS Information

**Use:** Finds the IP address associated with a domain name using DNS.

**Command:**
```cmd
nslookup google.com
```
### Practical Screenshot

![Dns Lookup](dns-lookup.png)

### 6. `getmac` – Display MAC Address

**Use:** Displays the physical (MAC) address of the computer's network adapters.

**Command:**
```cmd
getmac
```

### 7. `hostname` – Display Computer Name

**Use:** Displays the name of the computer connected to the network.

**Command:**
```cmd
hostname
```
### Practical Screenshot

![Hostname](hostname.png)

### 8. `netstat` – Display Network Connections

**Use:** Displays active network connections and listening ports on the computer.

**Command:**
```cmd
netstat
```

### 9. `arp -a` – Display ARP Table

**Use:** Displays the ARP table, which shows IP addresses and their associated MAC addresses known by the computer.

**Command:**
```cmd
arp -a
```

### 10. `ipconfig /flushdns` – Clear DNS Cache

**Use:** Clears the stored DNS information on the computer. This can help when troubleshooting certain DNS-related problems.

**Command:**
```cmd
ipconfig /flushdns
```

**Note:** Screenshots for certain commands have been intentionally omitted to maintain network and device privacy.

## 3. Practical Implementation

The following activities help understand basic network troubleshooting:

- Checking the computer's IP address.
- Viewing detailed network configuration.
- Testing internet connectivity using ping.
- Checking the route to a destination.
- Finding IP addresses using DNS.
- Identifying the MAC address.
- Viewing active network connections.
- Checking the ARP table.
- Clearing the DNS cache.

## 4. Learning Outcomes

After practising these commands, I learned how to:

- Check IP and MAC addresses.
- Understand basic network configuration.
- Test connectivity between computers.
- Understand the role of DNS.
- View network routes and active connections.
- Perform basic network troubleshooting.

## 5. Tools Used

- Windows Command Prompt (CMD)
- Windows Operating System
- Internet connection (for external connectivity tests)

---

**This section is part of my Windows CMD and Batch Scripting practice repository.**
