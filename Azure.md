- [Azure CLI commands in Azure Service Management (asm) mode](https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-command-line-tools/)
- [Managing the Cloud from the Command Line](http://www.hanselman.com/blog/ManagingTheCloudFromTheCommandLine.aspx)
- [Microsoft Azure Cross Platform Command Line](https://github.com/Azure/azure-xplat-cli)
- [How to Manage your Azure account from the command line](https://digitz.org/blog/azure-commandline-setup/)

# List all your Virtual Machines
    azure vm list

# Show details about your VirtualMachine
    azure vm show <name of your vm>

# Start the VM
    azure vm start <vm name>

# Stop the VM
    azure vm shutdown <vm name>

# Create an END point ( Means open a port )
    azure vm endpoint create <vm name> <public-port> [local-port]

# For example, if I wanted to open port 443 ( HTTPS ) on my vm named "centos7"
    azure vm endpoint create centos7 443 443

# Delete an end point
    azure vm endpoint delete [options] <vm-name> <endpoint-name>

# List all end points
    azure vm endpoint list <vm name>

# List OS images
    azure vm image list eastus canonical ubuntuserver
- https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-cli-ps-findimage/

# List subscription Id
    azure account list

# Docker machine
```sh
docker-machine create \
  --driver azure \
  --azure-subscription-id $SUB_ID \
  --azure-image "canonical:ubuntuserver:16.04.0-LTS:16.04.201608150" \
  --azure-location "eastus" \
  azure-machine
```

## Size
```sh
--azure-size "Standard_A2"
```
- https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-sizes/

## Other options
### Assign a static public IP address to the machine
    --azure-static-public-ip

## Make the specified port number accessible from the Internet
    --azure-open-port [port]

### More
    docker-machine create -d azure --help
