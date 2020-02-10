**# Event Queues**

Much of the NodeJS architecture is built around the use of events. All objects that emit events in NodeJS are instances of the EventEmitter constructor. EventEmitter’s are a great way to handle controlling asynchronous events. Functions can be registered as listeners for an event on instances of the EventEmitter class. These instances can emit events and pass the listener’s data.

OSI
In practical applications, multiple “disconnected” services can communicate with one another using various protocols using proprietary APIs. Generally, this is done through a central “Hub” server (or Queue) which receives all inbound messages, scrubs the content, and then broadcasts the OSI Model
Programmers and engineers have been able to network computers since the early 1970s. As the needs of networked computers evolved, there where many solutions developed to connect two ore more computers together and share information between them. Over time, several different conceptual models have also been developed to help describe the different networking solutions. 
![](https://i.pinimg.com/originals/96/fe/0b/96fe0be1f5e8f2e6cfbc6d6cd8950f34.jpg)


Encapsulated de capsulated 

Application browsers/ web app / visual interfaces 
HTTP / FTP / SMTP / DNS

Presentation 
translate -> compress -> encrypt & dcrypt 
SSH, JPG 
 
session = start and end/ authent authur/ keep tracking/ API, Sockets

Transport layer 
Segmentation: making data small segments , numbering it, sequence number 
flow control : amount of data that is transmitted 
Error control: automatic repeat request to keep checking uuntil the whole data is delivered
UDP -> user datagram connectionless transmission/ no feedback (broadcast movies / songs DNS TFTP games
TCP -> connection oriented / email , FTP 
So it transport segments to network layer

Network layer 
packets between network 
* logical addressing IPv4 v6 / every pc has unique address assigned by network layerso that each data packet is delivered (segemnts into packets)

* routing from source to destination / 
let say the network has unique ip address then each computer has a unique ip address 
suppose mask used  255.255.255.0 ( first 3 are network ,and last is host or pc ) so based on it it knows how to deliver and to whom ( IPv4 + mask)


* path determination
fast path 
OSPF open shortest path first 
BGP Border Gateway Protocol
IS-IS  Intermediate System to  Intermediate System

DataLink Layer 
logical addressing (network layer)
physical addressing (mac address ) whih is asssigned to each data packet to make the frame 
data link layer is embedded on NIC as software 
* Access the media using framing 
* Control how data is placed and received / CSMA / Lan keep an eye how to transmitt data cable optical fiper, air

physical layer 
segment - packet - frame - BITs 
signals based on type of layer 




