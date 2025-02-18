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

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/dev_dutt/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/dev_dutt/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{border:.5pt solid windowtext;}
.xl64
	{font-weight:700;
	border:.5pt solid windowtext;
	background:#FFC000;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Public   Cloud | Private Cloud | Hybrid Cloud | Community Cloud
-- | -- | -- | --
Trade off   CapEx vs Opex | Leverages to CapEX | Combine 2 or more   public, private and community cloud. | Sharing CapEx and   Opex
Pay as you go | Helps to reduce your   Opex | Manipulation of your   CapEx and OpEx to reduce cost | Helps to achieve   goals of organization
Supporta   Multitenants | Only intended for   single tenant | Resource Portability | Resource Portability



</body>

</html>

***

***

***
