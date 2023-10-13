# VPC Network Configuration Documentation

This documentation provides guidance on configuring the VPC network for a microservice-based website blog hosted on Azure. It covers the setup of SSH keys, VPC with internal and external subnets, application and network security groups, firewall rules, and the deployment of a virtual machine to the external subnet.

## SSH Key Setup

To enable secure remote access to the virtual machine, follow these steps to set up SSH keys:

1. Open a terminal window and run the following command to generate an SSH key pair:
   ```
   source $HOME/Scripts/setup/azure/azure-config.sh
   az sshkey create --name $sshKeyName --resource-group $resourceGroup --location $location --public-key $sshKeyPath
   ```
   This command generates an SSH key pair and saves the public key to the specified location.

## VPC Setup

The Virtual Private Cloud (VPC) provides network isolation and security for the microservice-based website. Follow these steps to set up the VPC with internal and external subnets:

1. Open a terminal window and run the following command to create the VPC and subnets:
   ```
   source $HOME/Scripts/setup/azure/azure-config.sh
   az group create --name $resourceGroup --location $location
   az network vnet create --name $vnetName --resource-group $resourceGroup --address-prefixes $vnetAddressPrefix --subnet-name $dmzsubnetName --subnet-prefixes $dmzsubnetAddressPrefix
   ```
   This command creates a VPC with internal and external subnets, using the specified IP ranges.

> Note: Consider following industry best practices for subnet sizing, route table configuration, and network security to optimize your VPC setup.

## Application and Network Security Groups

Security groups are used to control inbound and outbound traffic to the microservice-based website. Follow these steps to set up application and network security groups:

1. Open a terminal window and run the following commands to create the security groups:
   ```
   source $HOME/Scripts/setup/azure/azure-config.sh
   az network asg create --resource-group $resourceGroup --name myAsgWebServers --location $location
   az network asg create --resource-group $resourceGroup --name Servers --location $location
   az network nsg create --resource-group $resourceGroup --name $webNsg
   ```
   These commands create the necessary security groups for the microservice-based website.

> Note: To ensure secure network access, it is recommended to configure specific security group rules for both the application and network security groups. Consider following industry best practices to isolate internal and external machines effectively.

## Firewall Rules

Firewall rules are essential for controlling network traffic and protecting the microservice-based website. Follow these steps to configure firewall rules:

1. Ensure that the Cloudflare DNS IP range is stored in a configuration file.
2. Use a bash loop scripting to read the IP ranges from the configuration file and create the necessary firewall rules to forward traffic from the domain name and block port 80 and 443 traffic from other sources.

> Note: Consider leveraging Azure's built-in security features and follow best practices for managing firewall rules to enhance the security of your microservice-based website.

## Virtual Machine Deployment

A virtual machine (VM) is deployed to the external subnet to host the microservice-based website. Follow these steps to deploy the VM:

1. Open a terminal window and run the following command to create the VM:
   ```
   az vm create --resource-group $resourceGroup --name $vmName --image $vmImage --vnet-name $vnetName --subnet $dmzSubnetName --ssh-key-values $sshKeyValue --size $vmSize --os-disk-size-gb $vmDiskSize --output json --verbose
   ```
   This command creates a VM with the specified parameters, including the SSH key values and disk size.

> Note: After deploying the VM, consider additional configurations and software installations based on industry best practices. This may include optimizing the VM size, configuring Azure Security Center for enhanced security, and setting up monitoring and logging solutions.

## Summary

In this documentation, we have covered the configuration steps for the VPC network in a microservice-based website hosted on Azure. By following these steps, you will have set up SSH keys, created the VPC with internal and external subnets, configured application and network security groups, defined firewall rules, and deployed a virtual machine to the external subnet. To ensure a robust and secure network deployment, consider incorporating industry best practices for subnet design, security group rules, firewall configurations, and VM setup.