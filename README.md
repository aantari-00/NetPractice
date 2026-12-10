*This project has been created as part of the 42 curriculum by aantari.*

# NetPractice

## Table of Contents

- [01. Description](#01-description)
- [02. Project Objectives](#02-project-objectives)
- [03. Instructions](#03-instructions)
- [04. Networking Fundamentals](#04-networking-fundamentals)
- [05. Network Devices](#05-network-devices)
- [06. Network Communication](#06-network-communication)
- [07. IP Addressing](#07-ip-addressing)
- [08. Routing](#08-routing)
- [09. Resources](#09-resources)

---

## 01. Description

NetPractice is a practical networking project from the 42 curriculum designed to introduce the fundamental concepts of computer networks.

The project consists of 10 levels of increasing difficulty, where the objective is to fix incorrect network configurations and establish communication between devices.

Through this project, we explore how devices communicate, how IP addresses identify network interfaces, how subnet masks define networks, and how routers forward packets between different networks.

---

## 02. Project Objectives

The main objective of NetPractice is to develop a solid understanding of computer networking through practical exercises.

This project focuses on:

- Understanding how computers communicate within and across networks.
- Understanding the role of network interfaces, MAC addresses, and IP addresses.
- Learning how the OSI and TCP/IP models describe network communication.
- Understanding IPv4 addressing, subnet masks, CIDR, and subnetting.
- Calculating network addresses, broadcast addresses, and usable host ranges.
- Understanding the difference between switches and routers.
- Configuring default gateways and routing tables.
- Understanding how packets travel between different networks.
- Identifying and troubleshooting incorrect network configurations.
- Developing logical thinking and network problem-solving skills.

The goal is not simply to complete the 10 levels, but to understand why each network configuration works and how its different components interact.

---

## 03. Instructions

### 1. Installation

Download the NetPractice archive provided on the 42 project page and extract it:

```bash
tar -xzf net_practice.1.9.tgz
```

Navigate to the extracted directory.

### 2. Running NetPractice

Launch the training interface using:

```bash
bash run.sh
```

**or**

```bash
./run.sh
```

This script starts a local web server and opens NetPractice in your web browser.

If the script does not work, start the server manually:

```bash
python3 -m http.server 49242
```

Then open the following URL in your browser:

```text
http://localhost:49242
```

### 3. Completing the Levels

- Select Training mode.
- Enter your 42 Intra login.
- Read the communication goals of each level.
- Configure the available IP addresses, subnet masks, and routing tables.
- Click **Check again** to verify the configuration.
- Once all goals are validated, click **Get my config** to export the configuration.
- Repeat these steps until all 10 levels are completed.

### 4. Submission

The Git repository must contain:

- `README.md` written in English.
- 10 exported configuration files, one for each level.

All these files must be placed at the root of the repository.

---

## 04. Networking Fundamentals

### What is a Computer Network?

A computer network is a group of interconnected devices that communicate and exchange data using established communication protocols.

These devices can include computers, smartphones, servers, printers, switches, and routers.

Devices can be connected through wired technologies, such as Ethernet, or wireless technologies, such as Wi-Fi.

A network allows devices to:

- Exchange data and information.
- Share files and resources.
- Access shared services.
- Communicate with other devices.
- Share an Internet connection.

A computer network does not necessarily require an Internet connection. Devices connected to the same local network can communicate with each other without accessing the Internet.

### Why Were Computer Networks Created?

Before computer networks, computers operated as independent machines. Each computer had its own storage, resources, and applications.

This isolation created several problems:

- **Data sharing:** Transferring files between computers required physical storage devices.
- **Resource duplication:** Each computer needed its own equipment, such as printers and storage devices.
- **Limited communication:** Computers could not directly exchange information.
- **Data management:** Maintaining and updating information across multiple computers was difficult.

Computer networks were developed to overcome these limitations by allowing devices to communicate and share resources.

### Types of Networks

Computer networks are classified according to their geographical coverage, communication technologies, and purpose.

#### PAN (Personal Area Network)

A PAN is a small network used to connect personal devices within a short distance.

Examples:
- A smartphone connected to wireless headphones via Bluetooth.
- A smartwatch connected to a smartphone.

#### LAN (Local Area Network)

A LAN connects devices within a limited geographical area, such as a home, an office, or a school.

It allows devices to communicate and share resources without necessarily requiring an Internet connection.

Example: Several computers connected to the same switch.

#### WLAN (Wireless Local Area Network)

A WLAN is a type of LAN that uses wireless communication instead of physical cables.

Example: Computers and smartphones connected to the same Wi-Fi access point.

#### CAN (Campus Area Network)

A CAN connects multiple local networks within a campus or an organization.

Example: Connecting the networks of several university buildings.

#### MAN (Metropolitan Area Network)

A MAN connects networks across a city or a metropolitan area.

It covers a larger geographical area than a LAN but a smaller area than a typical WAN.

#### WAN (Wide Area Network)

A WAN connects networks across large geographical areas, such as cities, countries, or continents.

Routers and telecommunications infrastructure are commonly used to establish communication between distant networks.

Example: The Internet is the largest global interconnected network and an example of networking on a WAN scale.

---

## 05. Network Devices

- **NIC (Network Interface Card):** A hardware component that allows a device to send and receive data through a network using Ethernet or Wi-Fi.
- **Switch:** Connects devices within a local network and forwards frames to the appropriate port using a MAC address table, reducing unnecessary traffic.
- **Router:** Connects different networks and forwards packets based on destination IP addresses and its routing table. Each routed interface typically belongs to a different IP network.

---

## 06. Network Communication

Network devices use two main types of addresses to communicate:

### MAC Address (Media Access Control)

A MAC address is typically a 48-bit identifier associated with an Ethernet or Wi-Fi interface. It is used at the Data Link Layer (Layer 2) to deliver frames within a local network.

Example: `00:1A:2B:3C:4D:5E`

### IP Address (Internet Protocol)

An IP address is a logical address assigned to a network interface. It is used at the Network Layer (Layer 3) to identify interfaces and enable communication within and between networks.

Example: `192.168.1.10`

### Why Is a MAC Address Not Enough?

MAC addresses allow local communication but do not provide a hierarchical addressing system for routing between different networks.

IP addresses contain network and host information, allowing routers to determine where packets should be forwarded.

### OSI Model and TCP/IP Model

The OSI model is a conceptual framework that divides network communication into seven layers. It was developed to standardize network communication, simplify its complexity, and facilitate troubleshooting.

The TCP/IP model describes how network communication works using the protocols implemented in real networks, including the Internet. It consists of four layers.

| OSI Model       | TCP/IP Model   | Main Function                  |
| --------------- | -------------- | ------------------------------ |
| 7. Application  | Application    | Network services               |
| 6. Presentation | Application    | Data formatting and encryption |
| 5. Session      | Application    | Session management             |
| 4. Transport    | Transport      | End-to-end communication       |
| 3. Network      | Internet       | IP addressing and routing      |
| 2. Data Link    | Network Access | Frames and MAC addressing      |
| 1. Physical     | Network Access | Transmission of bits           |

#### The Seven OSI Layers

- **Layer 7 - Application:** Provides network services to applications, such as web browsing, email, and file transfer.
- **Layer 6 - Presentation:** Handles data formatting, encoding, compression, and encryption.
- **Layer 5 - Session:** Establishes, manages, and terminates communication sessions between applications.
- **Layer 4 - Transport:** Handles end-to-end data transmission, segmentation, and reliability using protocols such as TCP and UDP.
- **Layer 3 - Network:** Handles IP addressing and packet routing between different networks.
- **Layer 2 - Data Link:** Handles frame delivery between devices within a local network using MAC addresses.
- **Layer 1 - Physical:** Transmits raw bits through electrical signals, light pulses, or radio waves.

NetPractice mainly focuses on the Network Layer (Layer 3), particularly IP addressing, subnet masks, gateways, and routing. Understanding the Data Link Layer (Layer 2) is also useful for understanding local network communication and switches.

---

## 07. IP Addressing

IP addressing is a logical addressing system that allows devices to communicate within and between networks.

There are two main versions of the Internet Protocol:

### IPv4 (Internet Protocol Version 4)

IPv4 uses a 32-bit address divided into four groups of 8 bits called octets. Each octet has a decimal value between 0 and 255.

Example: `192.168.1.10`

- Address size: 32 bits.
- Number of octets: 4.
- Total possible addresses: 2^32 = 4,294,967,296.
- Representation: Dotted decimal notation.

### IPv6 (Internet Protocol Version 6)

IPv6 was introduced mainly to overcome IPv4 address exhaustion. It uses 128-bit addresses represented in hexadecimal notation.

Example: `2001:db8::1`

- Address size: 128 bits.
- Total possible addresses: 2^128.
- Representation: Hexadecimal notation.

NetPractice focuses exclusively on IPv4 addressing.

### Network Part and Host Part

An IPv4 address is divided into two parts:

- **Network Part:** Identifies the network to which the interface belongs.
- **Host Part:** Identifies the interface within that network.

The subnet mask determines which bits belong to the network part and which belong to the host part.

Example: `192.168.1.10/24`

- Network Part: `192.168.1`
- Host Part: `10`
- Network Address: `192.168.1.0`
- Subnet Mask: `255.255.255.0`

### Subnet Mask

A subnet mask is a 32-bit value used to separate the network part from the host part of an IPv4 address.

- Bits set to `1` represent the network part.
- Bits set to `0` represent the host part.

Example:

```text
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0

Binary Mask: 11111111.11111111.11111111.00000000
```

### CIDR (Classless Inter-Domain Routing)

CIDR allows flexible IP address allocation and routing without relying on traditional IP classes.

CIDR notation uses a prefix length (`/n`) to represent the number of network bits.

| CIDR | Subnet Mask     | Network Bits | Host Bits |
| ---- | --------------- | ------------ | --------- |
| /8   | 255.0.0.0       | 8            | 24        |
| /16  | 255.255.0.0     | 16           | 16        |
| /24  | 255.255.255.0   | 24           | 8         |
| /25  | 255.255.255.128 | 25           | 7         |
| /26  | 255.255.255.192 | 26           | 6         |
| /27  | 255.255.255.224 | 27           | 5         |
| /28  | 255.255.255.240 | 28           | 4         |
| /29  | 255.255.255.248 | 29           | 3         |
| /30  | 255.255.255.252 | 30           | 2         |

### Bitwise AND

The Bitwise AND operation is performed between an IP address and its subnet mask to obtain the network address.

```text
0 AND 0 = 0
0 AND 1 = 0
1 AND 0 = 0
1 AND 1 = 1
```

Example:

```text
IP:       192.168.1.130
Mask:     255.255.255.192 (/26)

IP:       11000000.10101000.00000001.10000010
Mask:     11111111.11111111.11111111.11000000
          -----------------------------------
Network:  11000000.10101000.00000001.10000000

Network Address: 192.168.1.128
```

**Formula:**

`Network Address = IP Address AND Subnet Mask`

### IPv4 Address Classes

Originally, IPv4 addresses were divided into five classes according to their first octet.

| Class | First Octet | Default Mask | Purpose                 |
| ----- | ----------- | ------------ | ----------------------- |
| A     | 1 - 126     | /8           | Large networks          |
| B     | 128 - 191   | /16          | Medium networks         |
| C     | 192 - 223   | /24          | Small networks          |
| D     | 224 - 239   | N/A          | Multicast               |
| E     | 240 - 255   | N/A          | Reserved / Experimental |

Classful addressing was replaced by CIDR because fixed network sizes caused inefficient IP address allocation.

### Public and Private IP Addresses

- **Public IP:** A globally unique IP address that can be routed over the public Internet.
- **Private IP:** An address used within private networks that is not directly routable over the public Internet.

Private IPv4 ranges:

| Range                         | CIDR |
| ----------------------------- | ---- |
| 10.0.0.0 - 10.255.255.255     | /8   |
| 172.16.0.0 - 172.31.255.255   | /12  |
| 192.168.0.0 - 192.168.255.255 | /16  |

### Special IPv4 Addresses

| Address         | Purpose                  |
| --------------- | ------------------------ |
| 127.0.0.0/8     | Loopback                 |
| 169.254.0.0/16  | Link-local communication |
| 0.0.0.0         | Unspecified address      |
| 0.0.0.0/0       | Default route            |
| 255.255.255.255 | Limited broadcast        |
| 224.0.0.0/4     | Multicast                |

Network and broadcast addresses cannot normally be assigned to host interfaces in traditional subnets.

---

## 08. Routing

Routing is the process of forwarding IP packets between different networks to reach their destination.

### Default Gateway

A default gateway is the router interface through which a host sends packets when no more specific route to the destination is available. The gateway must normally be reachable within the host's local network.

### Routing Table

A routing table contains information used to determine where packets should be forwarded.

- **Destination:** The target IP network or address.
- **Next Hop (Gateway):** The IP address of the next router.
- **Interface:** The outgoing network interface used to forward the packet.

### Types of Routes

- **Directly Connected Route:** A route to a network directly connected to an interface.
- **Static Route:** A route manually configured to reach a specific destination.
- **Dynamic Route:** A route automatically learned through routing protocols.
- **Default Route (0.0.0.0/0):** A fallback route used when no more specific route matches the destination.

### Routing Decision

When multiple routes match a destination IP address, the router selects the most specific route using the longest prefix match.

---

## 09. Resources

### References

- [Cisco Networking Basics](https://www.netacad.com/) - Networking fundamentals.
- [YouTube Networking Playlist](https://youtube.com/playlist?list=PL8s4OGp0649_e_Wbz5MlBgW5rBW-9hD0c&si=4KjTvb3XaMwryK_7)

### AI Usage

ChatGPT was used as a learning assistant throughout this project to:

- Explain networking concepts and their purposes.
- Provide practical examples and network diagrams.
- Practice subnetting and IP address calculations.