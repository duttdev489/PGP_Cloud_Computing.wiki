1. Cloud Concepts
2. Security
3. Technology
4. Billing and Pricing

* Passing Criteria Minimum 70% 

# Core Concepts and Terminologies

## Networking Terminologies

**1. What is a network?**
* 2 or more connected computers for 
`Sharing resources`
`Exchanging Data`
`Enabling electronic communications`

**2. What are  different protocols in networking?**

**Protocol:**

* combination of rules and standards that define a language that devices can use to communicate.
> **Transmission Control Protocol(TCP)**
* TCP is connection Oriented
* It Guarantees that receiver will receive all the packets in a correct order.
* Send + Acknowledge
> **User Datagram Protocol (UDP)**
* UDP is Connection less
* If a packet is missing, receiver need to send a request to receive the missing packet.
* Request and Response

**3. What is IP Address?**

* Internet Protocol (IP)
* Helps connect computer to other devices.
* E.g. 192.168.01 
> IPV4
* 16 bits each
> IPV6
* 128 bits each

**4.What is a Port?**

* A port is an endpoint for the network to communicate.
* At the software level, a port is a logical construct within an operating system that identifies a specific process or network service.
* Range 0- 65000

> With the help of IP addresses datagram tracks the destination machine.

> With the help of port number OS directs data to the specific application.

**5.What is a Client Server architecture?**

**Client**
* Client is a computer connected to a remote computer or server and uses the resources.
* It sends requests, and receives the response from the server.
* Client can only communicate to only one server at a given time.

**Server**
* Server is a software or hardware device that responds to requests made over a network.
* Server can serve multiple clients at a time.

**6. What is a router?**

A router is a networking device that forwards data packets between computer networks. It connects multiple networks, directing data traffic and ensuring that packets are sent to their intended destinations efficiently. Routers use headers and forwarding tables to determine the best path for data transmission, and they can also provide additional functionalities such as network address translation (NAT), firewall protection, and DHCP services.

Key functions of a router include:

Traffic Management: Routers manage data traffic between networks, helping to prevent congestion and ensuring reliable communication.
Packet Forwarding: They examine the destination IP address of incoming packets and determine the best route to send them to their destination.
Interconnectivity: Routers connect different networks, such as a local area network (LAN) to the internet, allowing devices to communicate across different network segments.

**7. What is a switch?**
A switch is a networking device that connects devices within a local area network (LAN) and uses MAC addresses to forward data only to the intended recipient device. Unlike a router, which connects different networks, a switch operates at the data link layer (Layer 2) of the OSI model and is primarily used to manage traffic within a single network.

Key functions of a switch include:

**A.Data Forwarding:** Switches receive incoming data packets and forward them only to the specific port connected to the destination device, reducing unnecessary traffic on the network.

**B.MAC Address Learning**: Switches maintain a MAC address table that maps MAC addresses to their corresponding ports, allowing them to make intelligent forwarding decisions.

**C.Collision Domain Segmentation:** Each port on a switch creates a separate collision domain, which helps to minimize collisions and improve overall network performance.

**D.Multicast and Broadcast Handling**: Switches can efficiently handle multicast and broadcast traffic, ensuring that such packets reach all relevant devices without overwhelming the network.

Overall, switches are essential components in modern networks, providing efficient communication and enhancing performance within LANs

**8.MAC Address**
* Media Access control
* A MAC (Media Access Control) address is a unique identifier assigned to network interfaces for communications on a physical network segment. It is used to identify devices at the data link layer (Layer 2) of the OSI model.

# Need of Cloud Computing
* Cost Effective
* Scalable
* Agility
* Flexible
* Elastic
* Highly Available and Secure

# Cloud Computing Deployment Models
## Public Cloud
* Services over the internet
* E.g. Gmail 
### Benefits of Public Cloud
* Reduce Time
* Cost Efficient
* Pay as you go
* Reliable
### Disadvantages of the Public Cloud
* Security Risks 
* Instabilities :  Security and configuration 
* Less Customizable 
## Private Cloud/On Premise
* Primary reason is Security
* Exclusively used by a single organization
* Only provide access to authorized users to improve control and data protection for organizations.
* E.g. Facebook, Google Drive
### Benefits of Private Cloud
* Customizable
* Highly Secure
### Disadvantages of Private Cloud
* Accessibility
* Maintenance cost :  IT Team , Time
## Hybrid Cloud
* Mix of both on premise and public cloud or community clouds
* Control access to data
* Storing sensitive ( On premises) and non-sensitive data ( on Public cloud)

### Benefits of Hybrid Cloud
* Flexibility and Control
* Cost Efficiency
* Reliability 
* Improved Versatility

### Disadvantages of Hybrid Cloud
* Cloud Compatibility 
* Low performance
* Complex Integration 

## Community Cloud
### Benefits of Community Cloud
* Secure
* Cost Efficient
* Flexible and Scalable
* Infrastructure Sharing

### Disadvantages of Community Cloud
* Slow adoption
* Fixed bandwidth
* Complex

## Cloud Computing Service Model
## Software as a Service (SaaS)
* Gmail
* if you use public transport to travel no need to worry about services
## Platform as a Service (PaaS)
* Elastic Beanstalk
* Renting ola for a short trip, no fuel cost, no driving 
## Infrastructure as a Service (IaaS)
* Elastic Compute Cloud (EC2)
* Rent a Car for a trip for 6 days


## On Premise:
Customer manage everything that includes:
* Networking
* Storage
* Servers
* Virtualization
* O/S
* Middleware
* Runtime
* Data
* Applications

## IaaS

### Vendor Manage
* Networking
* Storage
* Servers
* Virtualization
### Customer Manage
* O/S
* Middleware
* Runtime
* Data
* Applications
## PaaS

### Vendor Manage
* Networking
* Storage
* Servers
* Virtualization
* O/S
* Middleware
* Runtime
### Customer Manage
* Data
* Applications
## Software as a Service
Vendor manage everything that includes:
* Networking
* Storage
* Servers
* Virtualization
* O/S
* Middleware
* Runtime
* Data
* Applications


# Cloud Architecture Design Principles

## Well Architected Framework
### Operational Excellence
* To deliver business value and enhancing processes.
* Steps to make robust architecture

> **Prepare**

> **Operate**

> **Evolve**

* Manage and automate the modifications
* React to events
* To handle day to day activities effectively

### Security 
* Ability to protect your information, your system and assets

**How do you design systems with high security?**
>  Strong identity foundation

>  Enable transability

> Up to date system

> Automate Security practices

> Enable Encryption

> Keep people away from data

> Allow security events

> Tools to automate detection

> Detective control

> Infrastructure Protection

> Data protection

> Incident responses

###  Reliability
* Ability to protect your information
*  Ability of system recover from infrastructure or service disruption
* dynamically acquire computing resources
* Mitigate destructions such as misconfiguration or transient network issues.
* Focus on Preventing and recovering

### Performance Efficiency
* Ability to use compute resources efficiently to meet your system requirements
**Design Principles:**

1. Advanced technology
2. Global In minutes
3.Serverless infrastructure
4.Serverless architecture
5.Mechanical Sympathy

**Factor affecting to performance efficiency**

1. Selection
2. Monitoring
3. Review
4. Trade off

### Cost Optimization
Ability to run system to deliver business values at lowest prices.
**Design Principles:**
1. Pay only for what you use
2. Measure your efficiency
3. Manage application level service
4. Manage cost of ownership

The goal is to reduce high costs:

**Used tool to calculate your cost**

**Use cost effective resources**

**Matching supply on demand**

**Optimizing overtime**


### Sustainability

## Design principle and best practices using cloud

### Scalable
### Disposable Resources
### Automation
### Autoscaling
### Loose Coupling
### Serverless Storage



