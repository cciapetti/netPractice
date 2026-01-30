# NetPractice

*This project has been created as part of the 42 curriculum by cciapett*

## Description
NetPractice is a practical project about computer networks. The goal is to solve 10 not-working network configurations.

## Instructions
The root directory contsins 10 json files, which represent 10 solved configurations. 
To run the file *run.sh*: ./run.sh

## Resources
This project is about TCP/IP networking.

***Network***: Group of two or more devices that can communicate by sending and receving data between different devices or nodes. Internet is a Public Network.

***TCP***: Transmission Control Protocol is a communication protocol that enables nodes to communicate with each other. It is responsible for breaking data in small packages sending them over the network and then rebuilding them all back.

***IP***: Internet Protocol is a protocol that is responsible for addressing and routing packets of data so that they can travel across networks and arrive at the correct destination.
An IP address identifies a device on a network and the common used configuration is the IPv4.
Ipv4 address is composed by 32 bits divided into 4 octets (8 bits each). Each octet can have a decimal value between 0 to 255:

<div align="center"> 192.168.1.0 </div>

Each IP contains a part that identifies the network and a part which uniquely identifies the host used in that netweork. To understand how many bits are used in the network part,we can use the ***Subnet Mask***. A subnet mask is also composed by 32 bits divided into 4 octets. The bits set to 1 identify the network part, while the bits set to 0 identify the host part. A subnet mask can be represented also in the CIDR annotation.

| ***Subnet Mask*** | ***CIDR*** | ***Network*** | ***IP Address*** |
| :--- | :--- | :---: | :---: |
| 255.255.255.0 |/24 | 1 | 254 |
| 255.255.255.128 |/25 | 2 | 126 |
| 255.255.255.192 |/26 | 4 | 62 |
| 255.255.255.224 |/27 | 8 | 30 |
| 255.255.255.240 |/28 | 16 | 14 |
| 255.255.255.248 |/29 | 32 | 6 |
| 255.255.255.252 |/30 | 64 | 2 |
| 255.255.255.254 |/31 | 128 | 0 |


***Default gateway***: A default gateway is a node in a computer network that serves as an access point to another network, often the internet.

***Switch***: A switch is a device responsible for distributing packets of data between devices WITHIN the same network. A switch cannot talk to an external network.

***Router***: A router is a device responsible for connecting multiple networks together. Every router has an interface for every network it connects. Since it connects multiple networks together, the range of possible IP addresses  on one interface must never overlap the range of other interfaces. The router is also responsible for assigning a PRIVATE IP ADDRESS to any device connected to the network.

Private IP addresses:
| ***IP ADDRESS RANGE*** | ***Reserved*** |
| :--- | :--- |
| 10.0.0.0 - 10.255.255.255 | Class A private |
| 127.0.0.0 - 127.255.255.255 | Loopback and testing|
|172.16.0.0 - 172.31.255.255 | Class B private |
|192.168.0.0 - 192.168.255.255 | Class C private |

***Routing Table***: table of data stored in a router that lists routes to specific network destinations. It is composed by the DESTINATION and the NEXT-HOP. Next-hop refers to the closest router a data package must travel.