
# VPC Network Configuration Documentation


This documentation provides guidance on configuring the VPC network for a microservice-based website blog hosted on Azure. It covers the setup of SSH keys, VPC with internal and external subnets, application and network security groups, firewall rules, and the deployment of a virtual machine to the external subnet.

The code is listed in the bash build files in different steps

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

Thank you for providing the additional details. Based on your requirements, here is an expanded explanation and code for step 3 of configuring the firewall rules:

## Step 3: Firewall Rules

Firewall rules are essential for controlling network traffic and protecting the microservice-based website. In this step, we will configure the necessary firewall rules to meet the specified requirements.

1. Ensure that the Cloudflare DNS IP range is stored in a configuration file. You can download the IP ranges from the provided link and save them in a text file named `cloudflare_ips.txt`. The contents of the file should look like this:

```
173.245.48.0/20
103.21.244.0/22
103.22.200.0/22
103.31.4.0/22
141.101.64.0/18
108.162.192.0/18
190.93.240.0/20
188.114.96.0/20
197.234.240.0/22
198.41.128.0/17
162.158.0.0/15
104.16.0.0/13
104.24.0.0/14
172.64.0.0/13
131.0.72.0/22
```

2. Use a bash loop script to read the IP ranges from the configuration file and create the necessary firewall rules to forward traffic from the domain name and block port 80 and 443 traffic from other sources. Here's an example script:

```bash
#!/bin/bash

# Download the Cloudflare IP ranges text file
curl -o cloudflare_ips.txt https://www.cloudflare.com/ips-v4/

# Read the Cloudflare IP ranges from the downloaded file
while IFS= read -r ip_range; do
  # Allow inbound traffic from Cloudflare IP ranges on ports 80 and 443
  az network nsg rule create --resource-group $resourceGroup --nsg-name $webNsg --name AllowCloudflareHTTP --priority 100 --source-address-prefixes $ip_range --destination-port-ranges 80 --access Allow --protocol Tcp
  az network nsg rule create --resource-group $resourceGroup --nsg-name $webNsg --name AllowCloudflareHTTPS --priority 101 --source-address-prefixes $ip_range --destination-port-ranges 443 --access Allow --protocol Tcp
done < cloudflare_ips.txt

# Block inbound traffic from other sources on ports 80 and 443
az network nsg rule create --resource-group $resourceGroup --nsg-name $webNsg --name BlockHTTP --priority 200 --source-address-prefixes Internet --destination-port-ranges 80 --access Deny --protocol Tcp
az network nsg rule create --resource-group $resourceGroup --nsg-name $webNsg --name BlockHTTPS --priority 201 --source-address-prefixes Internet --destination-port-ranges 443 --access Deny --protocol Tcp

# Allow inbound traffic on port 41641 for Tailscale VPN
az network nsg rule create --resource-group $resourceGroup --nsg-name $webNsg --name AllowTailscaleVPN --priority 300 --source-address-prefixes '*' --destination-port-ranges 41641 --access Allow --protocol Tcp
```

In the context of Azure Network Security Groups (NSGs), the rules are evaluated in a sequential order based on their priority. When a network packet matches a rule, the evaluation stops, and the action defined in that rule is applied.

In the case of implementing a whitelist approach, it is not necessary to explicitly block the blacklist IPs before listing the whitelist IPs in the NSG rules. This is because the NSG rules are evaluated in order, and if a packet matches a whitelist rule, it will be allowed, and the evaluation will stop. If a packet does not match any whitelist rule, it will continue to the next rule in the NSG until a match is found or the end of the rules is reached.


This script reads each IP range from the `cloudflare_ips.txt` file and creates firewall rules accordingly. It allows inbound traffic from Cloudflare IP ranges on ports 80 and 443, blocks inbound traffic from other sources on ports 80 and 443, and allows inbound traffic on port 41641 for Tailscale VPN.

Note: Make sure to replace `$resourceGroup` and `$webNsg` with the appropriate variables representing the resource group and network security group names.


# Step 3: Virtual Machine Deployment

A virtual machine (VM) is deployed to the external subnet to host the microservice-based website. Follow the steps below to deploy the VM:

1. Create the VM by running the following command in a terminal window:
   ```

!/bin/bash
source ~/Scripts/setup/azure/azure-config.sh

# Run the VM creation command and capture the JSON output
vm_json=$(az vm create \
  --resource-group $resourceGroup \
  --name $vmName \
  --image Ubuntu2204 \
  --vnet-name $vnetName \
  --subnet $dmzSubnetName \
  --ssh-key-values $sshKeyValue  \
  --size $vmSize \
  --os-disk-size-gb $vmDiskSize \
  --output json \
  --verbose)

# Save the captured JSON output as Bash variables in a file
echo "$vm_json" > vm_variables.json

# Source the Bash variables from the file
source vm_variables.json

# Access the captured variables as needed
echo "VM Name: $name"
echo "VM IP Address: $publicIpAddress"
echo "VM OS Disk Size (GB): $storageProfile_osDisk_diskSizeGb"
   
    ```


   This command will create a VM with the specified parameters, including the SSH key values and disk size.

## Summary

In this documentation, we have covered the configuration steps for the VPC network in a microservice-based website hosted on Azure. By following these steps, you will have set up SSH keys, created the VPC with internal and external subnets, configured application and network security groups, defined firewall rules, and deployed a virtual machine to the external subnet. These steps adhere to best practices for network deployment on Azure, ensuring secure and efficient operation of the microservice-based website.

