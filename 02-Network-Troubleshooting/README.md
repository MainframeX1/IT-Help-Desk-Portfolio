
# Project 02 — Network Troubleshooting

## Project Overview

This hands-on lab demonstrates fundamental network diagnostic techniques used by IT Help Desk and Technical Support professionals to investigate connectivity and DNS issues.

## Objective

Analyze workstation network configuration, verify local and external connectivity, investigate DNS resolution, and trace network routes.

## Lab Environment

- Windows 11
- Windows Command Prompt
- Ethernet connection
- Local area network (LAN)

## Task 1 — Network Configuration

Command: `ipconfig`

Successfully identified the following:

- Active network adapter
- Private IPv4 address
- Subnet mask
- Default gateway

Learned how these components allow a workstation to communicate within and beyond its local network.

## Task 2 — Local Network Connectivity

Command: `ping <default-gateway>`

Results:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

Successfully verified communication between the workstation and local router.

## Task 3 — External Network Connectivity

Command: `ping 8.8.8.8`

Results:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average latency: 20 ms

Successfully verified connectivity beyond the local network.

## Task 4 — DNS Name Resolution

Command: `ping google.com`

Successfully resolved the domain name to an IP address and received four responses with 0% packet loss.

Learned how comparing IP-based connectivity with domain-based connectivity can assist in diagnosing DNS-related issues.

## Task 5 — DNS Lookup

Command: `nslookup google.com`

Successfully resolved the domain name to IPv4 and IPv6 addresses.

Learned how DNS translates domain names into IP addresses and how a domain can resolve to multiple addresses.

## Task 6 — Network Route Analysis

Command: `tracert google.com`

Successfully reached the destination in 12 hops.

Observed that some intermediate routers did not respond to traceroute requests, but the destination was successfully reached.

Learned that an intermediate timeout does not necessarily indicate a network failure.

## Skills Demonstrated

- TCP/IP fundamentals
- IPv4 and IPv6 awareness
- Network configuration analysis
- Local and external connectivity testing
- DNS diagnostics
- Packet loss and latency interpretation
- Network route analysis
- Technical documentation

## Workplace Application

These techniques can help IT support technicians investigate network connectivity issues and narrow down potential problems involving local networks, external connectivity, and DNS resolution.

## Outcome

Successfully performed baseline network diagnostics and verified connectivity.

## Project Status

Fundamentals completed.

Simulated network failure and resolution exercises will be added in future labs.


## Supporting Evidence

Personal information and identifying network details have been redacted for privacy.

### Network Configuration

![IP Configuration](screenshots/ipconfig.png)

### Local Network Connectivity

![Default Gateway Test](screenshots/ping-gateway.png)

### External Network Connectivity

![External Connectivity Test](screenshots/ping-external.png)

### DNS Name Resolution

![Domain Connectivity Test](screenshots/ping-domain.png)

### DNS Lookup

![DNS Lookup Results](screenshots/nslookup.png)

### Network Route Analysis

![Traceroute Results](screenshots/tracert.png)

## Follow-Up Diagnostic Testing

Additional diagnostic testing confirmed:

- Local gateway connectivity: 0% packet loss
- External connectivity: 0% packet loss
- External ping average latency: 12 ms
- Domain ping average latency: 13 ms
- Successful IPv4 and IPv6 DNS resolution
- Destination reached in 8 network hops

Network latency and routing may vary between tests.



