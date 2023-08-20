**Begin by opening the Windows Command Prompt application. Type “ipconfig /release”.**

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/e1ac7b0e-8d6a-447f-add1-d8814d1ff91f)

**Now go back to the Windows Command Prompt and enter “ipconfig /renew”.**

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/5bbce04d-7a4d-4389-9d93-411609934513)

**Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer the following questions.**

A. Are DHCP messages sent over UDP or TCP?

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/eaaab0aa-0ef7-4664-ad3d-f465d6f57278)

B. Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/7d74dd28-2f96-409c-b42b-1b7c17f3f295)

C. What is the link-layer (e.g., Ethernet) address of your host?

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/d8412e22-b7c7-415e-95a2-f589f47e1275)

D. What values in the DHCP discover message differentiate this message from the DHCP request message?

DHCP request packet.

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/32a54359-e6a6-4732-9fc7-50f2aae7ad86)
DHCP discover packet
![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/bcc50aad-9878-478a-b330-b412620c3b6a)

E. What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?
![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/bccceb2d-201c-4d4c-b704-a5ba1b8e5665)

The purpose of the transaction id field in DHCP is to differentiate request made by the user. Here first set of Discover/offer/Request/ACK has same transaction id which indicates all four packets deals with same request. The second four set of packets has another Transaction id. This indicates that these packets deals with the request which is different from previous one.

F. A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

Both client and server use the broadcasting address as the destination address in four(Discover/Offer/Request/ACK) packets. Here address of client is taken as 0:0:0:0 (which means any address) and the broadcasting address is 255:255:255:255.

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/440ffc9f-abdf-4d89-92e8-c67e02c86b7a)

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/7cb9a41f-d85f-47d7-aa73-a8faaa2c6573)

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/ad65bbb0-f87f-4d80-af30-a4f5e93f9509)

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/af88e017-3283-4d19-80ea-80731bf37982)

G. What is the IP address of your DHCP server?

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/952d0e0e-3f7b-4af7-81ca-cdbab4b8dd1b)

H. What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/aedfb25c-5f8c-4f54-b172-c7592d42c09c)

I. In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/3f8f753e-04df-4ef2-929c-ddc518845719)

J. Explain the purpose of the router and subnet mask lines in the DHCP offer message.

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/f5dd19af-6c4a-4057-b2b8-22f5609642ff)

The subnet mask line tells the client which subnet mask it should use.

K. In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

No, the client does not accept the Ip address.

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/b40eb5cd-0e7b-4c1d-b74b-718c3c1e147d)

L. Explain the purpose of the lease time. How long is the lease time in your experiment?

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/e231e19a-1810-4e59-9fe6-4bef9a4cad39)

The lease time in my experiment is 1 day. The purpose of this is the amount of time the DHCP server assigns an IP address to a client.

M. What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?

A DHCP release message is sent by the client to cancel the lease on an IP address given to it by the DHCP server.

N. Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.

![image](https://github.com/RagulKrishnan21/Internet-protocol-task-5/assets/140303514/673e2e9a-1d0e-4579-8e8e-d318a9642cb9)

The ARP packets that shown up are there in orders to help short out the MAC and IP address.