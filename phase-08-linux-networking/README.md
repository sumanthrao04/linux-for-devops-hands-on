# **Linux Networking – Complete DevOps / SRE Interview Preparation**

For a DevOps Engineer with **5 years of experience**, Linux networking is one of the most important subjects for interviews involving DevOps, Platform Engineering, Kubernetes and SRE.

You should be able to troubleshoot questions like:

- Why can't one Linux server communicate with another?
- Why is an application not accessible even though the service is running?
- Why is DNS resolution failing?
- How do you identify which process is listening on port 8080?
- How do you troubleshoot connection refused versus connection timed out?
- How do you troubleshoot network connectivity between Kubernetes nodes?

I'll explain the fundamentals, commands, practical exercises and interview questions, using your CentOS VirtualBox environment.

# **1. Understand Linux Networking Fundamentals**

Linux networking is the mechanism that allows Linux systems to communicate with other systems over a network.

As a DevOps engineer, you should understand these components:

**Basic Linux networking architecture**

**Application**

Nginx / Java / Docker / Kubernetes

**Transport layer**

TCP / UDP / Ports

**Network layer**

IP address / Routing / ICMP

**Data link and physical layers**

MAC address / Ethernet / Network interface

For interviews, understand the following concepts:

| Concept     | Meaning                                     |
| ----------- | ------------------------------------------- |
| IP address  | Identifies a network interface              |
| MAC address | Hardware/link-layer address                 |
| Subnet      | Divides an IP network                       |
| Gateway     | Routes traffic to other networks            |
| DNS         | Resolves domain names into IP addresses     |
| TCP         | Reliable, connection-oriented communication |
| UDP         | Connectionless communication                |
| Port        | Identifies a service endpoint               |
| Routing     | Determines where packets should go          |
| Firewall    | Controls network traffic                    |

# **2. IP Addressing**

An IP address identifies a network interface on an IP network.

There are two main versions.

## **IPv4**

IPv4 uses a 32-bit address.

Example:

```plaintext
192.168.1.10
```

IPv4 consists of four octets.

Each octet ranges from 0 to 255.

## **IPv6**

IPv6 uses a 128-bit address.

Example:

```plaintext
2001:db8::1
```

IPv6 was introduced to provide a much larger address space.

### **Private IP address ranges**

Very important for interviews.

| Classless private range       | CIDR           |
| ----------------------------- | -------------- |
| 10.0.0.0 – 10.255.255.255     | 10.0.0.0/8     |
| 172.16.0.0 – 172.31.255.255   | 172.16.0.0/12  |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

These ranges are used in internal networks and cloud VPCs.

**Interview question: What is the difference between public and private IP addresses?**

Answer:

A public IP address is globally routable over the internet, whereas a private IP address is used within internal networks and is not directly routable over the public internet.

Private IP communication with the internet typically requires NAT or another gateway mechanism.

## **3. Important Linux networking commands**

These commands are extremely important. Practise each one in your CentOS VM.

### **3.1 Check IP address**

```bash
ip addr
```

Short form:

```bash
ip a
```

Displays:

- Network interfaces.
- IPv4 addresses.
- IPv6 addresses.
- Interface state.

Example output:

```plaintext
ens33:
    inet 192.168.1.100/24
    state UP
```

### **3.2 Check network interfaces**

```bash
ip link show
```

This displays all network interfaces and their operational states.

Enable an interface:

```bash
sudo ip link set ens33 up
```

Disable an interface:

```bash
sudo ip link set ens33 down
```

Note: These commands may not persist after reboot if NetworkManager or another network configuration service manages the interface.

### **3.3 Check routing table**

```bash
ip route
```

Example:

```plaintext
default via 192.168.1.1 dev ens33
192.168.1.0/24 dev ens33
```

Explanation:

- `default`: Default route.
- `via 192.168.1.1`: Gateway.
- `dev ens33`: Network interface.

Add a temporary route:

```bash
sudo ip route add 10.10.10.0/24 via 192.168.1.1
```

Delete a route:

```bash
sudo ip route del 10.10.10.0/24
```

### **3.4 Check MAC address**

```bash
ip link show
```

Example:

```plaintext
link/ether 00:0c:29:ab:cd:ef
```

A MAC address is a link-layer address used for communication within the local network.

### **3.5 Check connectivity using ping**

```bash
ping google.com
```

Ping uses ICMP Echo Request and Echo Reply messages.

Test a specific IP:

```bash
ping 8.8.8.8
```

If the IP works but the domain does not, DNS resolution may be the problem.

However, ping failures alone don't prove that a host is unreachable: ICMP may be blocked.

### **3.6 Check DNS resolution**

```bash
nslookup google.com
```

Alternative:

```bash
dig google.com
```

Check which DNS servers are configured:

```bash
cat /etc/resolv.conf
```

Example:

```plaintext
nameserver 8.8.8.8
nameserver 1.1.1.1
```

Check DNS resolution through the system's configured name service:

```bash
getent hosts google.com
```

### **3.7 Check open ports**

```bash
ss -tulnp
```

This is one of the most important commands for DevOps interviews.

Options:

| Option | Meaning                     |
| ------ | --------------------------- |
| `-t`   | TCP                         |
| `-u`   | UDP                         |
| `-l`   | Listening sockets           |
| `-n`   | Numeric addresses and ports |
| `-p`   | Process information         |

Example:

```plaintext
LISTEN 0 128 0.0.0.0:8080
```

This indicates a process is listening on TCP port 8080 on all IPv4 interfaces.

Find a particular port:

```bash
sudo ss -tulnp | grep 8080
```

### **3.8 Check connectivity to a specific port**

```bash
nc -zv 192.168.1.20 8080
```

This checks whether a TCP connection can be established to the destination port.

Alternative:

```bash
telnet 192.168.1.20 8080
```

For application-level HTTP testing:

```bash
curl -v http://192.168.1.20:8080
```

### **3.9 Trace network route**

```bash
traceroute google.com
```

Alternative:

```bash
tracepath google.com
```

This helps identify the network hops between your server and destination.

### **3.10 Check network statistics**

```bash
ip -s link
```

Displays received and transmitted packet statistics and errors.

For detailed TCP statistics:

```bash
ss -s
```

# **4. TCP vs UDP – Very Important Interview Topic**

# **TCP**

**Connection-oriented**

- Reliable delivery
- Acknowledgements
- Retransmission
- Ordered data

  Examples: HTTP/1.1, HTTPS, SSH

# **UDP**

**Connectionless**

- No delivery guarantee
- No built-in retransmission
- Lower overhead
- No connection handshake

  Examples: DNS queries, DHCP, many streaming applications

### **Interview question: Explain the TCP three-way handshake.**

Answer:

TCP uses a three-way handshake to establish a connection between a client and server.

## **TCP three-way handshake**

**Client**

**Server**

1

**SYN**

Client requests connection.

2

**SYN-ACK**

Server acknowledges and responds.

3

**ACK**

Client acknowledges. Connection established.

TCP connection established

This handshake synchronizes sequence numbers and establishes the TCP connection.

### **Interview question: What is the difference between connection refused and connection timed out?**

**Connection refused:**

- The destination is reachable.
- The TCP connection is actively rejected.
- Commonly, no service is listening on that port, or a firewall actively rejects it.

**Connection timed out:**

- The connection did not receive a response within the timeout.
- Possible reasons include firewall drops, routing problems, network failure or an unresponsive destination.

This is a very common production troubleshooting question.

# **5. Important Network Ports to Remember**

| Port  | Protocol | Service                            |
| ----- | -------- | ---------------------------------- |
| 22    | TCP      | SSH                                |
| 53    | TCP/UDP  | DNS                                |
| 67/68 | UDP      | DHCP                               |
| 80    | TCP      | HTTP                               |
| 123   | UDP      | NTP                                |
| 443   | TCP      | HTTPS                              |
| 3306  | TCP      | MySQL                              |
| 5432  | TCP      | PostgreSQL                         |
| 6379  | TCP      | Redis                              |
| 8080  | TCP      | Common application port            |
| 9090  | TCP      | Common monitoring/application port |
| 9092  | TCP      | Kafka                              |
| 6443  | TCP      | Kubernetes API server              |
| 10250 | TCP      | Kubernetes Kubelet                 |

Remember: These are default or common ports. Applications can be configured to use different ports.

# **6. DNS – Domain Name System**

DNS converts domain names into IP addresses.

For example:

```plaintext
google.com → 142.250.x.x
```

When you execute:

```bash
curl https://google.com
```

The system needs to resolve the domain name before connecting to the destination IP.

### **DNS resolution flow**

**Application requests google.com**

**DNS resolver**

Checks local cache and configured resolution sources

**DNS server**

Resolves domain to IP address

**Application connects to destination IP**

### **Important DNS commands**

```bash
nslookup google.com
dig google.com
host google.com
getent hosts google.com
```

Check DNS configuration:

```bash
cat /etc/resolv.conf
```

Check hostname:

```bash
hostname
hostnamectl
```

Check local hostname resolution:

```bash
cat /etc/hosts
```

### **Important DNS record types**

| Record | Purpose                               |
| ------ | ------------------------------------- |
| A      | Maps domain to IPv4                   |
| AAAA   | Maps domain to IPv6                   |
| CNAME  | Alias to another domain               |
| MX     | Mail server                           |
| NS     | Name server                           |
| TXT    | Text records, verification, SPF, etc. |
| PTR    | Reverse DNS lookup                    |
| SRV    | Service location                      |

**Senior interview question: Application is working with IP but not with hostname. How do you troubleshoot?**

Answer:

I would suspect a DNS resolution issue.

My troubleshooting steps:

```bash
ping 8.8.8.8
nslookup example.com
dig example.com
cat /etc/resolv.conf
getent hosts example.com
```

Then I check DNS server reachability, DNS configuration, search domains and local hostname mappings.

I also verify whether the application uses the expected resolver configuration.

# **7. Linux Firewall Management**

A firewall controls incoming and outgoing network traffic based on configured rules.

On CentOS 7, you should understand both **firewalld and iptables**.

## **7.1 firewalld**

Check firewall status:

```bash
sudo systemctl status firewalld
```

Start firewall:

```bash
sudo systemctl start firewalld
```

Enable firewall at boot:

```bash
sudo systemctl enable firewalld
```

Check firewall rules:

```bash
sudo firewall-cmd --list-all
```

Open port 8080 permanently:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
```

Reload firewall:

```bash
sudo firewall-cmd --reload
```

Remove port:

```bash
sudo firewall-cmd --permanent --remove-port=8080/tcp
sudo firewall-cmd --reload
```

Check whether a port is allowed:

```bash
sudo firewall-cmd --query-port=8080/tcp
```

## **7.2 iptables**

iptables is a Linux firewall administration tool used to configure packet filtering rules.

List rules:

```bash
sudo iptables -L -n -v
```

Allow SSH:

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

Block a specific IP:

```bash
sudo iptables -A INPUT -s 192.168.1.50 -j DROP
```

Delete a rule:

```bash
sudo iptables -D INPUT -s 192.168.1.50 -j DROP
```

**Interview question: What is the difference between firewalld and iptables?**

Answer:

- iptables is a tool for configuring packet filtering rules.
- firewalld is a dynamic firewall management service.
- firewalld supports zones and runtime/permanent configurations.
- firewalld commonly uses nftables or iptables as its backend, depending on the system.

On CentOS 7, firewalld commonly uses the iptables backend.

# **8. Network Configuration in CentOS 7**

This is particularly relevant to your VirtualBox practice.

CentOS 7 commonly uses NetworkManager to manage network interfaces.

### **Check network service**

```bash
systemctl status NetworkManager
```

Start NetworkManager:

```bash
sudo systemctl start NetworkManager
```

Enable it at boot:

```bash
sudo systemctl enable NetworkManager
```

### **Use nmcli**

`nmcli` is a command-line utility for managing network connections through NetworkManager.

Check network devices:

```bash
nmcli device status
```

Show connection profiles:

```bash
nmcli connection show
```

Show active connections:

```bash
nmcli connection show --active
```

Show detailed device information:

```bash
nmcli device show
```

Set a static IP (example connection profile):

```bash
sudo nmcli connection modify ens33 \
ipv4.method manual \
ipv4.addresses 192.168.1.100/24 \
ipv4.gateway 192.168.1.1 \
ipv4.dns "8.8.8.8 1.1.1.1"
```

Apply changes:

```bash
sudo nmcli connection up ens33
```

Use your actual connection profile name and network settings, not the example values blindly.

### **Important CentOS 7 network configuration files**

| File                              | Purpose                                   |
| --------------------------------- | ----------------------------------------- |
| `/etc/sysconfig/network-scripts/` | Legacy network interface configuration    |
| `/etc/resolv.conf`                | DNS resolver configuration                |
| `/etc/hosts`                      | Local hostname mapping                    |
| `/etc/hostname`                   | Hostname configuration                    |
| `/etc/services`                   | Well-known service name and port mappings |

Example:

```bash
ls -l /etc/sysconfig/network-scripts/
```

You may see files such as:

```plaintext
ifcfg-ens33
```

Read the configuration:

```bash
cat /etc/sysconfig/network-scripts/ifcfg-ens33
```

# **9. Network troubleshooting tools – Advanced**

These commands will make you more confident in real production environments.

## **9.1 curl**

Used to test HTTP/HTTPS connectivity and application responses.

```bash
curl -I https://google.com
```

Verbose troubleshooting:

```bash
curl -v https://example.com
```

Test a specific destination IP while preserving the hostname:

```bash
curl -v --resolve example.com:443:192.168.1.20 \
https://example.com
```

## **9.2 tcpdump**

One of the most important commands for senior DevOps/SRE engineers.

It captures and analyses network packets.

Install:

```bash
sudo yum install tcpdump -y
```

Capture traffic on an interface:

```bash
sudo tcpdump -i ens33
```

Capture traffic on port 8080:

```bash
sudo tcpdump -i ens33 port 8080
```

Capture traffic from a specific IP:

```bash
sudo tcpdump -i ens33 host 192.168.1.20
```

Save packets to a file:

```bash
sudo tcpdump -i ens33 -w network.pcap
```

Read captured packets:

```bash
tcpdump -r network.pcap
```

**Interview question: When do you use tcpdump?**

Answer:

I use tcpdump when I need to investigate network-level issues such as TCP connection failures, packet drops, retransmissions, DNS problems and communication between application servers.

For example, if an application cannot connect to a database on port 3306, I capture traffic on that port and check whether packets are leaving the source server and whether responses are coming back.

## **9.3 traceroute**

```bash
traceroute 8.8.8.8
```

It helps identify network hops and where routing may be failing.

## **9.4 mtr**

`mtr` combines ping and traceroute functionality.

```bash
mtr google.com
```

It helps investigate latency and packet loss across network hops.

## **9.5 ethtool**

Used to inspect and configure Ethernet device parameters.

```bash
sudo ethtool ens33
```

Useful for checking:

- Link status.
- Network speed.
- Duplex mode.
- Supported link modes.

## **9.6 arp / ip neigh**

Used to inspect local network neighbor information.

```bash
ip neigh show
```

This displays IP-to-MAC address mappings maintained by the kernel.

## **9.7 netstat**

Legacy networking utility. You may encounter it in older enterprise environments.

```bash
netstat -tulnp
netstat -rn
netstat -an
```

Modern alternative:

```bash
ss -tulnp
ip route
```

# **10. Important Linux networking concepts for DevOps**

| Concept       | Explanation                                                |
| ------------- | ---------------------------------------------------------- |
| NAT           | Translates network addresses                               |
| SNAT          | Changes source IP address                                  |
| DNAT          | Changes destination IP address                             |
| CIDR          | Represents IP networks using prefix length                 |
| MTU           | Maximum transmission unit                                  |
| DHCP          | Automatically assigns IP configuration                     |
| ARP           | Resolves IPv4 addresses to MAC addresses on local networks |
| ICMP          | Used for network diagnostics and error reporting           |
| VLAN          | Logically separates network traffic                        |
| Bonding       | Combines multiple network interfaces                       |
| Reverse proxy | Forwards requests to backend servers                       |
| Load balancer | Distributes requests across backend servers                |
| Socket        | Communication endpoint identified by IP and port/protocol  |

### **What is NAT?**

NAT stands for Network Address Translation.

It translates IP addresses as packets pass through a router or gateway.

For example, private servers may access the internet through a shared public IP.

Types:

- SNAT: Changes source IP.
- DNAT: Changes destination IP.
- PAT: Uses port translation to allow multiple private connections to share a public IP.

### **What is MTU?**

MTU stands for Maximum Transmission Unit.

It is the maximum size of a packet payload that can be transmitted over a network interface without fragmentation at that layer.

A common Ethernet MTU is 1500 bytes.

Check MTU:

```bash
ip link show
```

Change MTU temporarily:

```bash
sudo ip link set ens33 mtu 1400
```

MTU mismatches can cause connectivity issues, especially in VPN, overlay and container networking environments.

### **What is a default gateway?**

A default gateway is the next-hop router used when the destination does not match a more specific route in the routing table.

Check:

```bash
ip route
```

Example:

```plaintext
default via 192.168.1.1 dev ens33
```

The system sends traffic destined for external networks to this gateway.

# **11. Most Important Linux Networking Interview Questions with Answers**

These are the questions I recommend preparing for your senior DevOps interviews.

## **Basic interview questions**

### **1. What is an IP address?**

An IP address is a logical address assigned to a network interface to identify it and enable communication over an IP network.

There are two versions: IPv4 and IPv6.

### **2. What is the difference between IPv4 and IPv6?**

- IPv4 uses 32-bit addressing.
- IPv6 uses 128-bit addressing.
- IPv4 example: `192.168.1.10`
- IPv6 example: `2001:db8::1`

IPv6 provides a significantly larger address space.

### **3. What is a subnet mask?**

A subnet mask identifies which portion of an IPv4 address represents the network and which portion represents the host.

Example:

```plaintext
IP:          192.168.1.10
Subnet mask: 255.255.255.0
CIDR:        /24
Network:     192.168.1.0
```

### **4. What is CIDR?**

CIDR stands for Classless Inter-Domain Routing.

It represents an IP network using an IP address and prefix length.

Example:

```plaintext
192.168.1.0/24
```

Here, `/24` means the first 24 bits represent the network portion.

### **5. What is the difference between TCP and UDP?**

TCP is connection-oriented and provides reliable, ordered data delivery.

UDP is connectionless and does not guarantee delivery or ordering.

TCP is commonly used for SSH and HTTPS. UDP is commonly used for DNS queries and DHCP.

### **6. Explain the TCP three-way handshake.**

The three steps are:

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges and responds.
3. ACK – Client acknowledges the response.

After this, the TCP connection is established.

### **7. What is DNS?**

DNS stands for Domain Name System.

It resolves human-readable domain names into IP addresses.

Commands:

```bash
nslookup google.com
dig google.com
```

### **8. What is DHCP?**

DHCP stands for Dynamic Host Configuration Protocol.

It automatically assigns network configuration such as IP address, subnet mask, gateway and DNS servers to clients.

The four main DHCP steps are DORA:

- Discover
- Offer
- Request
- Acknowledge

### **9. What is a default gateway?**

A default gateway is the router to which a system forwards traffic when there is no more specific matching route.

```bash
ip route
```

### **10. What is a MAC address?**

A MAC address is a link-layer address used to identify a network interface on a local network.

```bash
ip link show
```

## **Intermediate interview questions**

### **11. How do you check the IP address of a Linux server?**

```bash
ip addr show
```

Or:

```bash
hostname -I
```

### **12. How do you check listening ports?**

```bash
sudo ss -tulnp
```

It displays listening TCP/UDP sockets and associated processes where permissions allow.

### **13. How do you check whether port 8080 is open on another server?**

```bash
nc -zv 192.168.1.20 8080
```

I also use:

```bash
curl -v http://192.168.1.20:8080
```

The first checks TCP connectivity; the second tests HTTP communication.

### **14. How do you check network connectivity?**

```bash
ping 192.168.1.20
```

I also verify the route and application port:

```bash
ip route
nc -zv 192.168.1.20 8080
```

### **15. How do you check DNS resolution?**

```bash
nslookup example.com
dig example.com
getent hosts example.com
```

### **16. How do you check the routing table?**

```bash
ip route
```

For older systems:

```bash
route -n
```

### **17. What is the difference between connection refused and connection timed out?**

**Connection refused:** The destination actively rejected the connection, often because no service is listening.

**Connection timed out:** The connection attempt received no response within the allowed time. A firewall dropping traffic or a routing issue could cause this.

### **18. What is the difference between public and private IP?**

Public IPs are globally routable. Private IPs are intended for internal networks and require NAT or another routing mechanism for typical internet access.

### **19. What is the difference between firewalld and iptables?**

iptables is a firewall rule-management tool. firewalld provides dynamic firewall management with zones and runtime/permanent configurations.

### **20. What is NAT?**

NAT translates source or destination IP addresses as packets pass through a network gateway.

It is commonly used to allow private network systems to access public networks.

## **Advanced / Senior DevOps interview questions**

### **21. A Linux server can ping an IP but cannot access a website using its hostname. What will you check?**

**Answer:**

I suspect a DNS issue.

First, I check IP connectivity:

```bash
ping 8.8.8.8
```

Then DNS:

```bash
nslookup google.com
dig google.com
cat /etc/resolv.conf
```

I also check:

- DNS server reachability.
- `/etc/hosts` entries.
- DNS search domains.
- Resolver configuration.
- Firewall rules affecting DNS port 53.

### **22. Application is running, but users cannot access it. How do you troubleshoot?**

**Answer:**

I follow a layered troubleshooting approach.

**Step 1: Check application service**

```bash
systemctl status nginx
```

**Step 2: Check listening ports**

```bash
ss -tulnp | grep 8080
```

**Step 3: Check local application connectivity**

```bash
curl -v http://localhost:8080
```

**Step 4: Check server IP**

```bash
ip addr
```

**Step 5: Check firewall**

```bash
firewall-cmd --list-all
```

**Step 6: Check remote connectivity**

```bash
nc -zv server-ip 8080
```

**Step 7: Check logs**

```bash
journalctl -u nginx -n 100
```

I also check load balancer configuration, security groups, network ACLs and upstream application health when the server is hosted in AWS or Azure.

### **23. Server A cannot communicate with Server B. How do you troubleshoot?**

**Answer:**

I check connectivity layer by layer.

On Server A:

```bash
ip addr
ip route
ping <server-b-ip>
traceroute <server-b-ip>
nc -zv <server-b-ip> 8080
```

On Server B:

```bash
ss -tulnp
sudo firewall-cmd --list-all
```

If the issue is not clear, I capture traffic:

```bash
sudo tcpdump -i any host <server-a-ip>
```

I identify whether packets are reaching the destination and whether responses are coming back.

Then I investigate routing, firewalls, security groups, listening services and return paths.

### **24. What is a listening port?**

A listening port is a port on which an application or service is waiting for incoming connections.

Example:

```bash
sudo ss -lntp
```

If Nginx listens on port 80, clients can attempt to connect to that port, subject to network and firewall rules.

### **25. What is the difference between localhost and 0.0.0.0?**

`localhost` usually resolves to the loopback address `127.0.0.1` for IPv4.

`0.0.0.0` as a listening address means the application listens on all available IPv4 interfaces.

Example:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Only local IPv4 connections can reach this listener.

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

It listens on all IPv4 interfaces, subject to firewall and routing rules.

### **26. How do you identify which process is using port 8080?**

```bash
sudo ss -lntp | grep ':8080'
```

Alternative:

```bash
sudo lsof -i :8080
```

### **27. How do you troubleshoot high network latency?**

**Answer:**

I use the following tools:

```bash
ping <destination>
mtr <destination>
traceroute <destination>
ip -s link
ss -s
```

I investigate packet loss, retransmissions, interface errors, congestion, routing and application response times.

### **28. What is packet loss?**

Packet loss occurs when network packets fail to reach their intended destination.

Common causes:

- Network congestion.
- Faulty network interfaces.
- Routing problems.
- Firewall drops.
- Unstable network connections.

I use ping, mtr and tcpdump to investigate.

### **29. What is a reverse proxy?**

A reverse proxy receives requests from clients and forwards them to backend application servers.

Examples include Nginx, HAProxy and Envoy.

Benefits include:

- Load balancing.
- SSL/TLS termination.
- Request routing.
- Security.
- Caching.

### **30. What is the difference between a forward proxy and a reverse proxy?**

| Forward proxy                      | Reverse proxy                                  |
| ---------------------------------- | ---------------------------------------------- |
| Represents clients                 | Represents backend servers                     |
| Used for outbound access           | Used for inbound application traffic           |
| Can enforce client access policies | Can provide load balancing and TLS termination |
| Example: corporate web proxy       | Example: Nginx                                 |

### **31. What is a socket?**

A socket is a communication endpoint used by processes to exchange data.

A network socket is typically identified by protocol, IP address and port.

For example:

```plaintext
TCP 192.168.1.10:8080
```

### **32. What is the difference between a port and a socket?**

A port identifies a service endpoint within a transport protocol.

A socket is a communication endpoint. A TCP socket connection is identified by its source and destination IP addresses and ports, along with the protocol.

### **33. How do you capture network packets?**

```bash
sudo tcpdump -i any
```

To capture traffic on port 443:

```bash
sudo tcpdump -i any port 443
```

To save it:

```bash
sudo tcpdump -i any -w capture.pcap
```

### **34. How do you troubleshoot DNS failures in production?**

**Answer:**

I check DNS resolution using `dig`, `nslookup` and `getent`.

Then I verify:

1. Configured DNS servers.
2. DNS server connectivity.
3. UDP and TCP port 53.
4. DNS records and TTL.
5. Resolver configuration.
6. DNS forwarding and caching.
7. Whether the problem affects one server or multiple servers.

### **35. How does Linux networking work in Docker and Kubernetes?**

**Answer:**

Docker and Kubernetes use Linux networking capabilities such as network namespaces, virtual Ethernet interfaces, routing, bridges and iptables or nftables rules.

In Docker, containers typically have isolated network namespaces.

In Kubernetes, each Pod gets its own IP address and can communicate with other Pods according to the cluster networking implementation.

CNI plugins such as Calico and Cilium provide networking functionality.

For Kubernetes troubleshooting, I investigate:

- Pod IP address.
- Node IP address.
- CNI plugin health.
- Routes.
- Network policies.
- Service endpoints.
- DNS resolution.
- kube-proxy or the relevant service dataplane.

This is particularly important for Platform Engineer and SRE interviews.

# **12. Real-time Linux Networking Troubleshooting Scenarios**

These are the scenarios I would particularly recommend practising.

| Problem                             | First commands to investigate             |
| ----------------------------------- | ----------------------------------------- |
| Server has no internet              | `ip addr`, `ip route`, `ping 8.8.8.8`     |
| DNS not working                     | `dig`, `nslookup`, `cat /etc/resolv.conf` |
| Port is not accessible              | `ss -tulnp`, `nc -zv`                     |
| Application not accessible remotely | `curl`, `firewall-cmd`, `tcpdump`         |
| Server-to-server connectivity issue | `ping`, `traceroute`, `ip route`          |
| High network latency                | `mtr`, `ping`, `ss -s`                    |
| Connection refused                  | `ss -lntp`, `systemctl status`            |
| Connection timed out                | `tcpdump`, routing and firewall checks    |
| Network interface down              | `ip link`, `nmcli device status`          |
| Incorrect gateway                   | `ip route`                                |

## **13. Practical hands-on Linux Networking Lab**

Perform these exercises in your CentOS 7 VirtualBox machine.

**Networking practical checklist**

0/10

**1. Identify network interfaces**

ip addr\
ip link show

&#x20;Copy

**2. Find IP address and gateway**

hostname -I\
ip route

&#x20;Copy

**3. Test internet connectivity**

ping -c 4 8.8.8.8

&#x20;Copy

**4. Test DNS resolution**

nslookup google.com\
dig google.com

&#x20;Copy

**5. Check listening ports**

sudo ss -tulnp

&#x20;Copy

**6. Check network service**

systemctl status NetworkManager

&#x20;Copy

**7. Check firewall status**

sudo systemctl status firewalld\
sudo firewall-cmd --list-all

&#x20;Copy

**8. Install network troubleshooting tools**

sudo yum install -y bind-utils net-tools tcpdump traceroute nmap-ncat

&#x20;Copy

**9. Check network traffic statistics**

ip -s link\
ss -s

&#x20;Copy

**10. Capture network packets**

sudo tcpdump -i any -c 20

&#x20;Copy

Reset progress

## **14. Networking topics you should know for Kubernetes and Cloud**

Because you're targeting DevOps, SRE and Platform Engineering positions, don't stop with basic Linux networking.

Study these next:

| Topic                    | Why it matters                   |
| ------------------------ | -------------------------------- |
| Linux network namespaces | Container isolation              |
| Virtual Ethernet (veth)  | Container communication          |
| Linux bridges            | Connecting virtual interfaces    |
| iptables / nftables      | Packet filtering and NAT         |
| CNI                      | Kubernetes Pod networking        |
| CoreDNS                  | Kubernetes DNS                   |
| kube-proxy               | Kubernetes Service networking    |
| Calico / Cilium          | Kubernetes networking            |
| TCP retransmission       | Network troubleshooting          |
| TLS handshake            | Secure application communication |
| Load balancing           | Production traffic distribution  |

# **15. Test your Linux Networking knowledge**

Try these 8 questions before moving to advanced networking.

**Linux Networking Quiz**

0/8 answered

**1. Which command displays the Linux routing table?**

ip addr

ip route

ss -tulnp

dig

**2. Which protocol is connection-oriented?**

UDP

ICMP

TCP

ARP

**3. Which port is commonly used by DNS?**

22

53

80

443

**4. Which command identifies a process listening on port 8080?**

ip route

ss -lntp

dig

traceroute

**5. What does 0.0.0.0 mean when an application binds to it?**

Loopback only

All IPv4 interfaces

DNS server

Default gateway

**6. Which tool captures network packets?**

tcpdump

systemctl

rpm

chmod

**7. What is the purpose of a default gateway?**

Resolve DNS

Route traffic to other networks

Assign MAC addresses

Open firewall ports

**8. What does SYN-ACK represent?**

DNS response

TCP server acknowledgement and synchronization

UDP packet

Firewall rejection

Submit quiz

## **My recommended next learning sequence**

For your senior DevOps interview preparation, follow this order:

1. Linux fundamentals and architecture.
2. Package management – RPM, YUM, DNF.
3. Linux networking – current topic.
4. Process management and systemd.
5. Users, groups and permissions.
6. Storage, partitions and LVM.
7. Linux memory and CPU troubleshooting.
8. Bash scripting and automation.
9. SELinux and security.
10. Advanced Linux troubleshooting.

**My advice:** Don't just memorise `ping`, `netstat`, `ss` and `tcpdump`. Practise troubleshooting an actual application connectivity issue from the client machine to the server. That is the kind of explanation that makes a difference in a senior DevOps interview.