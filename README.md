# Introduction


This project focuses on the use of Wireshark, a powerful open-source packet sniffer and network
protocol analyzer. It enables real-time monitoring, capturing, and analysis of data packets traveling
across a network.

# Objective


1. To set up and configure Wireshark for live packet capture.
2. To capture and analyze network packets across different protocols.
3. To apply display filters for specific traffic types (TCP, HTTP, DNS, etc.).
4. To reconstruct and study data streams between client and server.
5. To interpret network statistics, graphs, and protocol hierarchies.
6. To understand the significance of packet analysis in cybersecurity and network
troubleshooting.

# Step-by-Step Guide

# Task 1: Setup the Environment
<summary><b>Wireshark was installed on the local system with Npcap support to enable live packet capturing.
The appropriate network interface (Wi-Fi) was selected to monitor all ongoing traffic </b></summary>

![image alt]()


# Task 2: Start Capturing Packets
<summary><b>The capture process began by clicking the “Start Capturing Packets” icon. Network activity such
as web browsing and ping requests was performed to generate traffic.</b></summary>
![image alt]()

# Task 3: Analyze Captured Traffic
<summary><b>Captured packets were displayed in real-time. Each packet showed details like Time, Source,
Destination, Protocol, and Info. By selecting a packet, deeper details were visible, including
Ethernet, IP, TCP/UDP, and application-level headers.</b></summary>

![image alt]()

# Task 4: Apply Filters
<summary><b>Filters were applied to isolate specific traffic types:
 TCP Filter: tcp — displayed only TCP packets, useful for connection-level analysis.
 HTTP Filter: http — filtered out web traffic, showing requests and responses between the
client and server.
These filters helped focus on specific communication patterns and troubleshoot targeted
connections.</b></summary>
![image alt]()

# Task 5: Reassemble and View Streams
<summary><b>Using “Follow TCP Stream,” complete client-server conversations were reconstructed. This
enabled observation of the full HTTP request/response sequence and application data exchange.</b></summary>
![image alt]()

# Task 6: Save and Export Data
<summary><b>Captured data was saved as .pcap files for later offline analysis and reporting. Exported logs and
summaries were used to interpret patterns in traffic behavior</b></summary>
![image alt]()


# Task 7: Generate Statistics and Graphs
<summary><b>Wireshark’s built-in tools — such as Protocol Hierarchy, Conversations, and IO Graphs —
were used to visualize data flow and protocol distribution. The protocol hierarchy graph revealed
that the majority of traffic was TCP-based, with smaller portions of DNS and HTTP packets.</b></summary>
![image alt]()







