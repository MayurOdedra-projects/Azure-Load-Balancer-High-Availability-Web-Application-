# Azure-Load-Balancer-High-Availability-Web-Application-
Azure Load Balancer — High Availability Web Application 
Objective: Build a highly available web application infrastructure with secure virtual machine access and automated deployment 
capabilities on Azure. 
Tools & Technology: Azure Virtual Machines, Azure Load Balancer, Azure Bastion, Azure Virtual Network, Azure CLI. 
Process: 
• Deployed multiple Azure Virtual Machines behind an Azure Load Balancer to distribute incoming application traffic 
efficiently. 
• Configured health probes to ensure traffic routing only to healthy backend servers, improving service reliability. 
• Implemented Azure Bastion for secure VM administration while eliminating public exposure of RDP/SSH ports 
Result/Impact: Achieved high application availability, strengthened security posture, and established a repeatable automated de
ployment process. 
Azure Multi-Region Virtual Network Deployment for Secure Application–Database Connectivity 
Objective: Architect and deploy a secure multi-region Azure network infrastructure to enable private communication between 
geographically distributed application and database tiers. 
Tools & Technology: Azure Virtual Network (VNet), Azure VNet Peering, Azure Virtual Machines (Standard DS1 v2), Azure 
Portal. 
Process: 
• Provisioned isolated virtual networks in the East US and Southeast Asia Azure regions to host database and application 
tiers, respectively.  
• Deployed Standard DS1 v2 virtual machines within each VNet to serve as test endpoints for validating connectivity.  
• Configured VNet peering to establish secure, private communication across regions using the Azure backbone network.  
Result/Impact: Implemented a secure, resilient, and low-latency multi-region network architecture that met organizational secu
rity requirements while enabling seamless communication for distributed application workloads. 
