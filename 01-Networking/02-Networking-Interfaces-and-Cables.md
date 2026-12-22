# Self Notes for Interfaces and Cables

# RJ-45 Ports 
<img width="920" height="376" alt="image" src="https://github.com/user-attachments/assets/9693c192-b4e6-420f-82b0-a4612460a334" />

RJ stands for Registered Jack

# Bits and Bytes

* Bit \= 0, 1  
* Byte \= 00001010 (8bits \= 1byte)  
* Speed is measured in bits per second (Kbps, Mbps, Gbps etc)  
* More conversions:  
  * 1 Kilobit (Kb) \= 1000 bits  
  * 1 Megabit (Mb) \= 1,000,000 bits  
  * 1 Gigabit (Gb) \= 1,000,000,000 bits  
  * 1 Terabit (Tb) \= 1,000,000,000,000 bits

# Ethernet Standards (UTP)

* These standards are defined in the IEEE 802.3 standard in 1983  
* IEEE \= Institute of Electrical and Electronics Engineers  
* UTP \= Unshielded Twisted Pair  
* UTP cables are twisted to protect against the EMI (Electromagnetic Interference)

<img width="1400" height="933" alt="image" src="https://github.com/user-attachments/assets/94019873-c360-40e0-8f48-9ba90f75e10f" />

| Speed | Common Name | IEEE Standard | Informal Name | Maximum Length |
| :---- | :---- | :---- | :---- | :---- |
| 10 Mbps | Ethernet | 802.3i | 10BASE-T | 100m |
| 100 Mbps | Fast Ethernet | 802.3u | 100BASE-T | 100m |
| 1 Gbps | Gigabit Ethernet | 802.3ab | 1000BASE-T | 100m |
| 10 Gbps | 10GIg Ethernet | 802.3an | 10GBASE-T | 100m |

## Straight Through Cable and Crossover Cable 

<img width="1400" height="533" alt="image" src="https://github.com/user-attachments/assets/7b404871-1fc3-492c-8828-8ce2f0dccab6" />

| Device | Transmit (Tx) | Receive (Rx) |
| :---- | :---- | :---- |
| Router | 1 and 2 | 3 and 6 |
| Firewall | 1 and 2 | 3 and 6 |
| PC | 1 and 2 | 3 and 6 |
| Switch | 3 and 6 | 1 and 2 |

# Fibre Optic Connections
<img width="621" height="212" alt="image" src="https://github.com/user-attachments/assets/cf06132a-e9c1-438d-a347-549d558f2273" />

<img width="2000" height="2000" alt="image" src="https://github.com/user-attachments/assets/c576c3bf-01e3-472d-b380-b3d450af1150" />

## Multimode Fibre Optic Cables

* Core diameter is wider than single mode fibre optic  
* Allows multiple angles (modes) of light waves to enter the fibreglass core  
* Allows longer cables than UTP, but shorter cables than single mode fibre  
* Cheaper than single mode fibre

## Singlemode Fibre Optic Cables

* Core diameter is narrower than multimode fibre optic  
* Light enters at a single angle (mode) from the laser based transmitter  
* Allows longer cables than both UTP and multimode fibre optic  
* More expensive than multimode fibre optic

## 

## Standards

| Informal Name | IEEE Standard | Speed | Cable Type  | Maximum Length |
| :---- | :---- | :---- | :---- | :---- |
| 1000BASE-LX | 802.3z | 1Gbps | Multi or Single | 550 m (MM) 5 Km (SM) |
| 10GBASE-SR | 802.3ae | 10Gbps | Multi | 400 m |
| 10GBASE-LR | 802.3ae | 10Gbps | Single | 10 Km |
| 10GBASE-ER | 802.3ae | 10Gbps | Single | 30 Km |

# Difference b/w UTP and FIbre

| UTP  | Fibre Optic |
| ----- | ----- |
| Lower Cost  | Higher Cost  |
| Shorter maximum distance (\~100m) | Longer maximum distance |
| Can be vulnerable to EMI, but Twisted nature protects it | No vulnerability to EMI |
| RJ-45 ports are cheaper | SFP ports are expensive |
| Emit/Leak faint signal outside the cable, which can be copied (security risk) | Does not emit any signal outside the cable (No security risk) |

# Packet Tracer Lab 2: 
<img width="1470" height="565" alt="image" src="https://github.com/user-attachments/assets/8dd0c7de-3add-4280-9363-7f12ad84d1eb" />


### Source \- [Free CCNA v1.1 200-301 \| Complete Course 2026](https://youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ&si=SnCJ8g7rp72bQQzE)

