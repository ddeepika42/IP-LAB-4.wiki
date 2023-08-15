# Understanding transport layer protocol

## 1. Open the pcap file “tcp” in Wireshark to answer the following questions. 
a.What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?
 **IP adress: 192.168.14.163**
 **TCP port number:51035**
![1 a](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/b96c8c57-3858-446b-80fc-400a48bc2fc4)

b.What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?
 **Destination Address:142.250.195.196**
 **Destination Port:443**

c.What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment? 
![1 c](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/e757973c-a51f-4fea-bbb6-99f0401fcfae)
-The sequence number of the TCP SYN segment is **1** since it is used to imitate the TCP connection
between the client computer and gaia.cs.umass.edu.
-Flags section, the Syn flag is set to **0** which indicates that this
segment is a SYN segment.

d.What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?
![1 d](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/ef6e4b2a-766d-4af6-83a4-9d317491e849)
The sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN is **1**

The value of the acknowledgement field in the SYNACK segment is **1**. The value of the
ACKnowledgement field in the SYNACK segment is determined by the server gaia.cs.umass.edu.
The server adds 1 to the initial sequence number of SYN segment form the client computer. For
this case, the initial sequence number of SYN segment from the client computer is 0, thus the
value of the ACKnowledgement field in the SYNACK segment is 1.

e.What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.



