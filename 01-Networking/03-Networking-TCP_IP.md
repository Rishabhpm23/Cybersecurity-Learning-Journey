# Self Notes on TCP/IP

# Protocols and Standards

* A protocol is a set of rules defining how data should be communicated between devices over the network. The “languages” that computers use to communicate  
* A standard is an agreed upon specification that describes how a protocol or technology should work  
* With vendor neutral standards devices of all types can communicate with each other. Eg: Apple macbook can access website hosted on web server running linux

# Who Defines these Standards

* IEEE \- Institute of Electrical and Electronic Engineers  
  * Ethernet 802.3  
  * Wi-Fi 802.11  
* IETF \- Internet Engineering Task Force  
  * TCP, IP, UDP, HTTP, DNS etc  
  * Publishes standards in documents called RFCs \- Requests for Comments

# Layered Model

* Networks do many jobs to move data, like physically transmitting signals, locally delivering a LAN, routing traffic between networks etc  
* A Layered model lets us group jobs into layers. Each layer has a specific role. Each layer uses services of the layer below to provide services to the layer above  
* Protocols live mostly at one layer  
  * IP, TCP, HTTP etc  
  * Together they form a stack (network stack)  
* A model is a description not a law. Different textbooks/courses use slightly different models (4-layer, 5-layer etc)

# TCP/IP Model

<img width="515" height="388" alt="image" src="https://github.com/user-attachments/assets/90fa954c-ccd9-4c78-9554-2d6cda59a381" />

### Physical Layer

* This layer sends a receives bits as electrical, optical or radio signals over the medium   
* Defines things like cables, connectors, signal levels and link speeds  
* Eg: copper UTP cables, Fibre optic cables, Wi-Fi radio and antenna

### Network Layer

* This layer provides hop-to-hop delivery of messages on a local network  
  * A hop is one step along the path between 2 devices  
  * From one router or host, to the next router or host   
  * Switches don't count for a hop, as a switch just extends the local network, allowing multiple devices to connect   
* Uses MAC (Media Access Control) address to identify interfaces  
* Protocols used:   
  * Ethernet (IEEE 802.3)  
  * Wi-Fi (IEEE 802.11)

### Internet Layer

* This layer provides end to end delivery between hosts across multiple networks  
  * Internet \= internetwork (between networks)  
* Uses IP addresses to identify hosts in the network   
* Routers operate mainly at this layer, using the messages’s destination IP to forward the message toward its final destination host  
* Protocols used:  
  * IP (IPv4, IPv6)  
  * ICMP (Internet Control Message Protocol)

### Transport Layer 

* Provides end to end communication between application processes  
* Uses port numbers to identify the processes on each host  
* Runs mainly on the communicating hosts. Routers normally operate based on IP (Internet Layer), not on the transport information  
* Protocols used:  
  * UDP (User Datagram Protocol) \- Simple and efficient  
  * TCP (Transmission Control Protocol) \- More robust features beyond basic message delivery

### Application Layer

* This is where the network communications meet the applications. Usually called Layer 7 (more info later)  
* Defines how applications processes format, send and interpret data  
* Protocol used:  
  * Browsing web pages (HTTP/HTTPS)  
  * Transferring file (FTP/TFTP)  
  * Sending/receiving email (SMTP/POP3/IMAP)  
* Network infrastructure devices (routers, switches) dont care about application layer details  
  * They just move messages across the network  
  * Only the communicating hosts interpret the data

# PDUs
<img width="1034" height="668" alt="Screenshot 2026-12-23 at 1 09 55 PM" src="https://github.com/user-attachments/assets/f35f460e-1c4c-4b57-9f7c-17edfe202876" />


# Encapsulation and Decapsulation 
<img width="1470" height="495" alt="Screenshot 2026-12-23 at 1 09 32 PM" src="https://github.com/user-attachments/assets/4374b958-0253-4b03-a9d2-b3d33ab62332" />

### Source \- [Free CCNA v1.1 200-301 \| Complete Course 2026](https://youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ&si=SnCJ8g7rp72bQQzE)

