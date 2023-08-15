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
![1 e](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/bc4c5d99-3c6f-4334-b045-14269ef31b47)

Sequence Number:1(relative sequence number)

f.Plot the RTT graphusing Wireshark.
![f](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/6a10f828-865c-4674-a693-e97eb245ea97)

g.What is the length of each of the first six TCP segments(HTTP POST)?
![image](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/6ddc2e1b-9557-4570-a84a-90776018daba)

The Length of each of the first six segments(HTTP Post):**1400,1388**
The length of each of the following five TCP segments is **1388**bytes

h.Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?
There is no retransmitted segments in the trace file since in the time sequence graph (stevens),
all sequence numbers are monotonically increasing
![1 h](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/1c355044-0c56-467e-b8ce-040c0e61c715)

i.What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.
Throughput Calculation of successful data transferred from source to destination within the time period. Higher Throughput means reliable fast daata transfer

Difference between the total data = 98708-1 = 98707

Total transmission time can be calculated by the Difference of Time in first ACK segment and Time in the last ACK segment.
**Total time is 5.802904 - 1.517647** = **4.285257**.

Throughput of this TCP Connection = Total Data Transmitted/Total Time. 
**Throughput=98707/4.285257=23,034 Bytes/Sec**
![time1](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/664c53a5-643d-4e6c-b3be-9b99ac83e72a)
![time2](https://github.com/ddeepika42/IP-LAB-4/assets/59677495/b479208e-afb5-4ac0-af55-4f232be82243)





