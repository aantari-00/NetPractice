*This project has been created as part of the 42 curriculum by aantari.*

# NetPractice

## Description

NetPractice is a practical introduction to computer networking in the 42 curriculum. The project consists of 10 exercises in a browser-based network simulator. Each level presents a network with incorrect or incomplete settings. The goal is to adjust the available configuration so that the required devices can communicate.

The project focuses on IPv4 addressing, subnet masks, network and host addresses, default gateways, and routing between networks. It also helps develop a systematic approach to diagnosing connectivity problems by examining network diagrams and the simulator's logs.

## Instructions

### Run the training interface

1. Download the NetPractice archive provided with the project and extract it into a folder.
2. Open a terminal in the extracted folder and run:

   ```sh
   ./run.sh
   ```

3. If the script does not work, start a local web server from the same folder:

   ```sh
   python3 -m http.server 49242
   ```

   Then open `http://localhost:49242` in a web browser.
4. Enter the login `aantari` in the training interface to load the personal training configuration.
5. For each of the 10 levels, read the objectives, adjust the editable (unshaded) fields, and click **Check again** to test the configuration. Read the logs if a goal fails.
6. After completing each level, click **Get my config** to export its configuration. Save a separate file for every level before moving on.


## Networking Concepts Studied

- **IPv4 addressing:** A 32-bit logical address identifies an interface within an IP network. Addressing enables communication within and between networks.
- **Subnet masks and CIDR:** A subnet mask separates the network portion of an IPv4 address from its host portion. Prefixes such as `/24`, `/25`, and `/26` express the number of network bits.
- **Network, broadcast, and usable host addresses:** Subnet calculations help identify a network's boundaries and which addresses can be assigned to hosts.
- **Switches and routers:** A switch connects devices within a local network, while a router forwards IP packets between different networks using its interfaces and routing table.
- **Default gateway:** A host sends traffic for destinations outside its local subnet to a router configured as its default gateway.
- **Routing tables and static routes:** Routes specify destination networks and next hops. Both the forward path and the return path must be valid for successful communication.
- **Default routes:** A route such as `0.0.0.0/0` matches destinations when no more specific route applies.
- **OSI and TCP/IP models:** Layered models help explain networking responsibilities, from physical transmission and local delivery to IP routing and end-to-end transport.
- **MAC addresses and ARP:** MAC addresses support local link-layer delivery, and ARP resolves IPv4 addresses to link-layer addresses on an Ethernet-style local network.
- **Private and public IPv4 addresses:** Private addresses are used within private networks; public addresses are globally routable subject to routing and policy.

## Approach and Troubleshooting

For each exercise, I identify the source and destination devices, determine their subnets, and check whether communication is local or requires a router. When routing is needed, I examine the gateway, destination route, next hop, and return path. I then use **Check again** and the simulator logs to find and correct any remaining issues.

## Resources

### References

- [NetPractice project subject](https://projects.intra.42.fr/) — project requirements and evaluation instructions (available through the 42 platform).
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IPv4 fundamentals.
- [RFC 950: Internet Standard Subnetting Procedure](https://www.rfc-editor.org/rfc/rfc950) — background on IPv4 subnetting.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — private IPv4 address ranges.
- [RFC 826: Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826) — ARP fundamentals.
- [RFC 4632: Classless Inter-domain Routing](https://www.rfc-editor.org/rfc/rfc4632) — CIDR addressing and routing.

### AI Usage

I used ChatGPT as a learning assistant to clarify networking concepts, work through examples of IPv4 subnetting and routing, and understand the roles of interfaces, gateways, switches, and routers. It also helped organize explanations and draft this README. The exercise configurations must be checked in the NetPractice simulator, and I remain responsible for understanding and explaining the submitted work.
