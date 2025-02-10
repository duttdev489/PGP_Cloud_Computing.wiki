# Network Foundations
## Amazon Virtual Private Cloud (VPC)

* Amazon Virtual Private Cloud provides a private location to launch AWS resources in an isolated virtual network.
* Amazon VPC supports services to monitor your network traffic, like Amazon VPC Flow Logs, Amazon Cloud Watch, and VPC Traffic Monitoring

## AWS Transit Gateway

* AWS Transit Gateway is a service to manage and simplify the connection and peering for your Amazon VPCs.

## AWS Private Link
* AWS Private Link helps to establish secure and private connectivity between:
>1.  Amazon VPCs
>1.  AWS Services within your Region or inside another Amazon VPC
>1.  And your on premises network



# Hybrid Connectivity
## AWS Direct Connect
* If you need to connect your data center to AWS, you can use **AWS Direct Connect** to establish a private and dedicated connection.
## AWS Cloud WAN
* If you need to connect cloud routing and software-defined wide area networks (SD-WANs), you can use AWS Cloud WAN to provide a central dashboard for making the connections between your offices, data centers, and Amazon VPCs.
* You can also use Amazon Transit Gateway to connect your Amazon VPCs and on premise networks.
## AWS Client VPN
* If you need to connect remote team access, you can use AWS Client VPN to securely connect your remote team to AWS and  your on premises resources.
## AWS Site-to-Site VPN
* If you need to connect remote offices to AWS, you can use AWS site-to-Site VPN to create secure and encrypted connections quickly.
# Edge networking
## Amazon CloudFront
* It delivers data, videos, applications and **application programming interfaces** (API) with lower latency and higher transfer speeds.
## Amazon Route53
* It is the **Domain Name System** (DNS) for AWS. It sends your customers to  your applications by translating names like google.com into numeric IP address like 192.05.167.1 that computers uses.
## AWS Global Accelerator
* It optimizes your user traffic, from the user to your application.

**Network Security Services that sit at the edge too**
### AWS Shield Standard
> AWS Shield Standard defend traffic through an AWS Edge location from **distributed detail of service (DDoS)** and malicious web attacks at no additional charge to you.
### AWS WAF
> AWS WAF adds application protection to integrate your own rules or by using **Managed Rules for AWS WAF**.
# Network Security
As you build and manage your network on AWS, there are multiple network and application protection services, resources, and tools to:

* Protect your environment.
* Inspect and filter traffic to prevent unauthorized access.
* Enforce fine-grained security policies at every network control point across your organization.
* Meet compliance requirements.

**Security is a shared responsibility**

**Customer is responsible for the security in the cloud**

**AWS is responsible for the security of the cloud**

Network security helps to prevent attacks that could degrade your network's responsiveness or expose valuable data to unintended individuals. The AWS services grouped as network security, when properly configured, can help maintain your network's high availability and responsiveness. These network security services can be configured for always-on detection and automatic inline threat mitigations to maximize availability and application responsiveness. 

## AWS Firewall Manager
* **AWS Firewall Manager** help to centrally configure and manage your firewall rules.
## AWS Shield
* AWS Shield adds a safeguard to your applications against DDoS attacks.
## AWS Network Firewall
* AWS Network Firewall deploys network security access for your Amazon VPC.
## AWS WAF
* AWS WAF protects your web application from common web exploits.

AWS provides your network and application security teams with services that address their particular protection needs and compliance requirements. AWS network and application protection services add fine-grained protections at the host-level, network-level, and application-level boundaries. 

# Application Networking
## Amazon API Gateway
* Amazon API Gateway creates, maintains, and secures API at any scale.
## AWS App Mesh
* AWS App Mesh connects containers and microservices with application-level networking.
## AWS Cloud Map
* AWS Cloud Map discovers access to the most recent resources and services.