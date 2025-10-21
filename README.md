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


![image alt](https://github.com/hostzubair/Wireshark/blob/213a3e5936798dd16bdc4f08151dafd860289e12/Images/Screenshot%20(56).png)


# Task 2: Start Capturing Packets
<summary><b>The capture process began by clicking the “Start Capturing Packets” icon. Network activity such
as web browsing and ping requests was performed to generate traffic.</b></summary>


![image alt](https://github.com/hostzubair/Wireshark/blob/213a3e5936798dd16bdc4f08151dafd860289e12/Images/Screenshot%20(57).png)

# Task 3: Analyze Captured Traffic
<summary><b>Captured packets were displayed in real-time. Each packet showed details like Time, Source,
Destination, Protocol, and Info. By selecting a packet, deeper details were visible, including
Ethernet, IP, TCP/UDP, and application-level headers.</b></summary>

![image alt](https://github.com/hostzubair/Wireshark/blob/213a3e5936798dd16bdc4f08151dafd860289e12/Images/Screenshot%20(58).png)

# Task 4: Apply Filters
<summary><b>Filters were applied to isolate specific traffic types:


 TCP Filter: tcp — displayed only TCP packets, useful for connection-level analysis.


 HTTP Filter: http — filtered out web traffic, showing requests and responses between the
client and server.

These filters helped focus on specific communication patterns and troubleshoot targeted
connections.</b></summary>

<summary><b>TCP Filter</b></summary>

![image alt](https://github.com/hostzubair/Wireshark/blob/213a3e5936798dd16bdc4f08151dafd860289e12/Images/Screenshot%20(59).png)

<summary><b>HTTP Filter</b></summary>

![image alt](https://github.com/hostzubair/Wireshark/blob/213a3e5936798dd16bdc4f08151dafd860289e12/Images/Screenshot%20(61).png)


# Task 5: Reassemble and View Streams
<summary><b>Using “Follow TCP Stream,” complete client-server conversations were reconstructed. This
enabled observation of the full HTTP request/response sequence and application data exchange.</b></summary>


![image alt](https://github.com/hostzubair/Wireshark/blob/213a3e5936798dd16bdc4f08151dafd860289e12/Images/Screenshot%20(64).png)


# Task 6: Save and Export Data
<summary><b>Captured data was saved as .pcap files for later offline analysis and reporting. Exported logs and
summaries were used to interpret patterns in traffic behavior</b></summary>

![image alt](https://github.com/hostzubair/Wireshark/blob/213a3e5936798dd16bdc4f08151dafd860289e12/Images/Screenshot%20(67).png)


# Task 7: Generate Statistics and Graphs
<summary><b>Wireshark’s built-in tools — such as Protocol Hierarchy, Conversations, and IO Graphs —
were used to visualize data flow and protocol distribution. The protocol hierarchy graph revealed
that the majority of traffic was TCP-based, with smaller portions of DNS and HTTP packets.</b></summary>


![image alt](https://github.com/hostzubair/Wireshark/blob/213a3e5936798dd16bdc4f08151dafd860289e12/Images/Screenshot%20(69).png)

# Result


Protocol Breakdown:TCP and HTTP were the dominant protocols observed, indicating ongoing
web traffic. DNS requests were also identified, corresponding to domain lookups performed during
browsing.


Traffic Flow: Analysis of IP conversations showed active communication between the local
device and various remote web servers.


Application Data: By following the TCP streams, complete HTTP sessions were reconstructed,
confirming normal client-server communication patterns.


Network Health Indicators: No evidence of packet loss or retransmission was detected,
suggesting stable network performance.


Security Observations: Some unencrypted HTTP packets revealed plaintext information,
highlighting the importance of using HTTPS for secure data transmission.


# Conclusion


The project successfully demonstrated how Wireshark can be used to capture, analyze, and
interpret network traffic. Through filtering, packet inspection, and protocol analysis, a deep
understanding of how data flows through a network was achieved.


Wireshark proved to be a valuable tool for both troubleshooting and cybersecurity, offering
insights into communication behavior and potential vulnerabilities.


This hands-on experience reinforces the importance of network visibility in ensuring secure and
efficient network operations.






