
# VPC Network Configuration Documentation


This documentation provides guidance on configuring the VPC network for a microservice-based website blog hosted on Azure. It covers the setup of SSH keys, VPC with internal and external subnets, application and network security groups, firewall rules, and the deployment of a virtual machine to the external subnet.

# Step 1 Network setup

## SSH Key Setup

SSH keys are used for secure remote access to the virtual machine. Follow the steps below to set up SSH keys:

1. Generate an SSH key pair by running the following command in a terminal window:
   ```
   source $HOME/Scripts/setup/azure/azure-config.sh
   az sshkey create --name $sshKeyName --resource-group $resourceGroup --location $location --public-key $sshKeyPath
   ```
   
This command will take a local key, and upload it to azure where it can be used in the project resource group. 

## VPC Setup

This network will have an external and internal network for security

1. Create the VPC and subnets by running the following commands in a terminal window:
   ```
   source $HOME/Scripts/setup/azure/azure-config.sh
   az group create --name $resourceGroup --location $location
   az network vnet create --name $vnetName --resource-group $resourceGroup --address-prefixes $vnetAddressPrefix --subnet-name $dmzsubnetName --subnet-prefixes $dmzsubnetAddressPrefix
az network vnet create --name $vnetName --resource-group $resourceGroup --address-prefixes $vnetAddressPrefix --subnet-name $internalSubnetName --subnet-prefixes $internalSubnetAddressPrefix
```

   These commands will create a VPC with internal and external subnets, using the specified IP ranges.

# Step 2: Security

## Application and Network Security Groups

Security groups are used to control inbound and outbound traffic to the microservice-based website. Follow the steps below to set up application and network security groups:

1. Create the necessary security groups by running the following commands in a terminal window:
   ```
   source $HOME/Scripts/setup/azure/azure-config.sh
   az network asg create --resource-group $resourceGroup --name $webServers --location $location
   az network asg create --resource-group $resourceGroup --name $internalServers --location $location
   az network nsg create --resource-group $resourceGroup --name $webNsg

   az network nsg create --resource-group $resourceGroup --name $internalNsg
   ```
   This is important because the two groups need to be isolated from eachother

## Firewall Rules

Firewall rules are essential for controlling network traffic and protecting the microservice-based website. Follow the steps below to configure firewall rules:

1. Ensure that the Cloudflare DNS IP range is stored in a configuration file.
2. Use a bash loop scripting to read the IP ranges from the configuration file and create the necessary firewall rules to forward traffic from the domain name and block port 80 and 443 traffic from other sources.



# Step 3: Virtual Machine Deployment

A virtual machine (VM) is deployed to the external subnet to host the microservice-based website. Follow the steps below to deploy the VM:

1. Create the VM by running the following command in a terminal window:
   ```
   az vm create --resource-group $resourceGroup --name $vmName --image $vmImage --vnet-name $vnetName --subnet $dmzSubnetName --ssh-key-values $sshKeyValue --size $vmSize --os-disk-size-gb $vmDiskSize --output json --verbose
   ```
   This command will create a VM with the specified parameters, including the SSH key values and disk size.

## Summary

In this documentation, we have covered the configuration steps for the VPC network in a microservice-based website hosted on Azure. By following these steps, you will have set up SSH keys, created the VPC with internal and external subnets, configured application and network security groups, defined firewall rules, and deployed a virtual machine to the external subnet. These steps adhere to best practices for network deployment on Azure, ensuring secure and efficient operation of the microservice-based website.

