## Pages
- [[Overview|Azure-Overview]]
- [[Compute|Azure-Compute]] - App Service, WebJobs, Functions
- [[Storage|Azure-Storage]] - Blobs, Disks, Files, Queues, Tables
- [[Databases|Azure-Databases]] - SQL Server, MySQL, Postgres, CosmosDB, MongoDB, Redis
- [[Messaging & Queues|Azure-Messaging-&-Queues]] - Storage Queues, Service Bus, Notification Hub, IoT Hub
- [[Network|Azure-Network]]

## Azure Active Directory
- [Github organization](https://github.com/azuread)

### Articles
- [Help protect a web API by using bearer tokens from Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-devquickstarts-webapi-dotnet)
  - [Example](https://github.com/AzureADQuickStarts/WebAPI-Bearer-DotNet/)
- [Multiple Domain Support for Federating with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/connect/active-directory-aadconnect-multiple-domains)
- [How Azure subscriptions are associated with Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/active-directory-how-subscriptions-associated-directory)
- [Authentication Scenarios for Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-scenarios)

#### ASP.NET Core
- [Integrating Azure AD into an ASP.NET Core web app](https://azure.microsoft.com/en-us/resources/samples/active-directory-dotnet-webapp-openidconnect-aspnetcore/)
- [Integrating Azure AD (v2.0 endpoint) into an ASP.NET Core web app](https://azure.microsoft.com/en-us/resources/samples/active-directory-dotnet-webapp-openidconnect-aspnetcore-v2/)

### Libraries
#### .NET
- https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet
- https://github.com/AzureAD/microsoft-authentication-library-for-dotnet
- https://github.com/AzureAD/azure-activedirectory-library-for-dotnet

#### Javascript
- https://github.com/AzureAD/azure-activedirectory-library-for-nodejs
- https://github.com/AzureAD/azure-activedirectory-library-for-js
- https://github.com/AzureAD/microsoft-authentication-library-for-js

## Application Insights
- [Monitor Azure web app performance](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-azure-web-apps)
- [Set up Application Insights for your ASP.NET website](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-asp-net)
- [Instrument web apps at runtime with Application Insights](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-monitor-performance-live-website-now)
- [Application Insights for web pages](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-javascript)
- [Diagnose exceptions in your web apps with Application Insights](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-asp-net-exceptions)
- [Explore .NET trace logs in Application Insights](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-asp-net-trace-logs)
- [Debug Snapshots on Exceptions in .NET Apps](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-snapshot-debugger)

### Resources
- https://github.com/marcinbudny/applicationinsights-owinextensions
- https://github.com/Microsoft/ApplicationInsights-JS

## Azure API Management
- [What is API Management?](https://docs.microsoft.com/en-us/azure/api-management/api-management-key-concepts)

## Third party services
- [How to Send Email Using SendGrid with Azure](https://docs.microsoft.com/en-us/azure/app-service-web/sendgrid-dotnet-how-to-send-email)
- [How to use Twilio for voice and SMS capabilities from Azure](https://docs.microsoft.com/en-us/azure/twilio-dotnet-how-to-use-for-voice-sms)

## CLI
- [Azure CLI 2.0: Command reference](https://docs.microsoft.com/en-us/cli/azure/)

### List all your Virtual Machines
    azure vm list

### Show details about your VirtualMachine
    azure vm show <name of your vm>

### Start the VM
    azure vm start <vm name>

### Stop the VM
    azure vm shutdown <vm name>

### Endpoints (port)
#### Create (open)
    azure vm endpoint create <vm name> <public-port> [local-port]

Example: open 80 on "azure-machine" VM
    azure vm endpoint create azure-machine 80 80

#### Delete
    azure vm endpoint delete [options] <vm-name> <endpoint-name>

#### List
    azure vm endpoint list <vm name>

### List OS images
    azure vm image list eastus canonical ubuntuserver
- https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-cli-ps-findimage/

### List subscription Id
    azure account list

### Docker machine
```sh
docker-machine create \
  --driver azure \
  --azure-subscription-id $SUB_ID \
  --azure-image "canonical:ubuntuserver:16.04.0-LTS:16.04.201608150" \
  --azure-location "eastus" \
  azure-machine
```

#### Options
##### Size
```sh
--azure-size "Standard_A0"
```
- https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-linux-sizes/

##### Assign a static public IP address to the machine
    --azure-static-public-ip

##### Make the specified port number accessible from the Internet
    --azure-open-port [port]

##### More
    docker-machine create -d azure --help

## Reference
- [Azure CLI commands in Azure Service Management (asm) mode](https://azure.microsoft.com/en-us/documentation/articles/virtual-machines-command-line-tools/)
- [Managing the Cloud from the Command Line](http://www.hanselman.com/blog/ManagingTheCloudFromTheCommandLine.aspx)
- [Microsoft Azure Cross Platform Command Line](https://github.com/Azure/azure-xplat-cli)
- [How to Manage your Azure account from the command line](https://digitz.org/blog/azure-commandline-setup/)
- [Using CLI to Capture and Deploy VMs](https://alexandrebrisebois.wordpress.com/2015/08/22/using-azure-cli-to-capture-and-deploy-a-centos-virtual-machine/)

## Tools
- [Azure Node SDK Essentials for VS Code](https://marketplace.visualstudio.com/items?itemName=azuresdkteam.azurenodeessentials)

## Training
- [Microsoft Visual Academy](https://mva.microsoft.com/)
  - [Introduction to Azure IoT](https://mva.microsoft.com/en-US/training-courses/introduction-to-azure-iot-17611?l=uxXUIs4rD_606218965)
- [Microsoft Azure IaaS Monitoring and Management - Getting Started](https://www.pluralsight.com/courses/azure-iaas-monitoring-management-getting-started?twoid=1af2b97f-60fe-462c-887a-3285f8a41447)
- [Managing Infrastructure with Microsoft Azure - Getting Started](https://www.pluralsight.com/courses/managing-infrastructure-microsoft-azure-getting-started?twoid=1af2b97f-60fe-462c-887a-3285f8a41447)
- [Microsoft Azure Virtual Machines - Getting Started](https://www.pluralsight.com/courses/azure-vms-getting-started?twoid=1af2b97f-60fe-462c-887a-3285f8a41447)
- [Developing with .NET on Microsoft Azure - Getting Started](https://www.pluralsight.com/courses/developing-dotnet-microsoft-azure-getting-started?twoid=1af2b97f-60fe-462c-887a-3285f8a41447)
- [Developing with Node.js on Microsoft Azure - Getting Started](https://www.pluralsight.com/courses/developing-nodejs-microsoft-azure-getting-started?twoid=1af2b97f-60fe-462c-887a-3285f8a41447)
- [Azure Friday](https://azure.microsoft.com/en-us/resources/videos/index/?series=azure-friday)

### Certification
- [Advance your skills with Azure training and certification](https://azure.microsoft.com/en-us/learn/skills/?wt.mc_id=AID605646_QSG_PD_SCL_156084&utm_source=t.co&utm_medium=referral)

## MSDN
- [Monthly Azure credit for Visual Studio Enterprise subscribers](https://azure.microsoft.com/en-us/offers/ms-azr-0063p/)

## Comparison
- [AWS re:Invent 2016 Announcements - an Azure Perspective](http://anthonychu.ca/post/aws-reinvent-2016-announcements/)

## See also
- [[Visual Studio Team Services|VSTS]]