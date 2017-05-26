## Azure Active Directory
- [Github organization](https://github.com/azuread)

### Articles
- [Help protect a web API by using bearer tokens from Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-devquickstarts-webapi-dotnet)
  - [Example](https://github.com/AzureADQuickStarts/WebAPI-Bearer-DotNet/)
- [Multiple Domain Support for Federating with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/connect/active-directory-aadconnect-multiple-domains)

### Libraries
#### .NET
- https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet
- https://github.com/AzureAD/microsoft-authentication-library-for-dotnet
- https://github.com/AzureAD/azure-activedirectory-library-for-dotnet

#### Javascript
- https://github.com/AzureAD/azure-activedirectory-library-for-nodejs
- https://github.com/AzureAD/azure-activedirectory-library-for-js
- https://github.com/AzureAD/microsoft-authentication-library-for-js

## App Service
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/)

### Deployment slots
- [Set up staging environments in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service-web/web-sites-staged-publishing)
- [Azure web app deployment slots and testing in production](https://ppolyzos.com/2016/10/09/azure-web-app-deployment-slots-and-testing-in-production/)
- [Why Azure Deployment Slots are Awesome and How to Use Them](https://stackify.com/azure-deployment-slots/)

### WebJobs
- [What is the Azure WebJobs SDK](https://docs.microsoft.com/en-us/azure/app-service-web/websites-dotnet-webjobs-sdk)
- [Using WebJobs in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service/app-service-webjobs-readme)
- [Deploy WebJobs using Visual Studio](https://docs.microsoft.com/en-us/azure/app-service-web/websites-dotnet-deploy-webjobs)
- [Run Background tasks with WebJobs](https://docs.microsoft.com/en-us/azure/app-service-web/web-sites-create-web-jobs)
- [Create a .NET WebJob in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service-web/websites-dotnet-webjobs-sdk-get-started)
- [Azure WebJobs SDK Extensions](https://github.com/Azure/azure-webjobs-sdk-extensions)
  - [Samples](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/src/ExtensionsSample/Samples)
- [Deploying and Schedule Azure WebJobs from VSTS to Azure Web App (With bonus CRON Scheduling)](https://blogs.msdn.microsoft.com/tfssetup/2016/05/18/deploying-and-schedule-azure-webjobs-from-vsts-to-azure-web-app-with-bonus-cron-scheduling/)
- [Building and Deploying Azure WebJobs via Visual Studio Online](https://www.skylinetechnologies.com/Blog/Skyline-Blog/November-2015/%E2%80%8BBuilding-and-Deploying-Azure-WebJobs-via-Visual-S)
- [How to use Azure queue storage with the WebJobs SDK](https://docs.microsoft.com/en-us/azure/app-service-web/websites-dotnet-webjobs-sdk-storage-queues-how-to)
- [Introducing Windows Azure WebJobs](http://www.hanselman.com/blog/IntroducingWindowsAzureWebJobs.aspx)

### Azure Functions and WebJobs
- [Choose between Flow, Logic Apps, Functions, and WebJobs](https://docs.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs)
- [Azure Webjobs vs Azure Functions : How to choose](http://stackoverflow.com/questions/36610952/azure-webjobs-vs-azure-functions-how-to-choose)

### Azure Functions
#### Overview
- Built upon WebJobs SDK 
- Can be serverless (pay per execution) or ran on a specific App Service plan (manual scale)

#### Articles
- [Go serverless for the enterprise with Microsoft Azure Functions](https://www.youtube.com/watch?v=8x5sBBUP6pM)
- [A Step-by-Step Guide to Creating Functions Within Azure’s IoT Hub](https://www.10thmagnitude.com/tech-blog/step-step-guide-creating-functions-within-azures-iot-hub/)
- [Schedule code execution with Azure Functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer)
-[How can I use NuGet packages in my Azure Functions?](https://stackoverflow.com/questions/36411536/how-can-i-use-nuget-packages-in-my-azure-functions)

#### Reference
- [Azure Functions C# developer reference](https://docs.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp)
- [Azure Functions JavaScript developer guide](https://docs.microsoft.com/en-us/azure/azure-functions/functions-reference-node)

#### Examples
- http://functionlibrary.azurewebsites.net/
- [Serving Static Files from Azure Functions](http://anthonychu.ca/post/azure-functions-static-file-server/)
- [Running Scheduled Executables in Azure Functions](http://anthonychu.ca/post/azure-functions-scheduled-executables/)


## [Azure Scheduler](https://azure.microsoft.com/en-us/services/scheduler/)
- [Docs](https://docs.microsoft.com/en-us/azure/scheduler/)

## Azure File Storage
### Tools
- [Storage Explorer](http://storageexplorer.com/)

### Videos
- [Azure File Storage with Windows](https://www.youtube.com/watch?v=B-mlFENkqfg)

## Messaging / Queues

### Comparison
- [What messaging queue should I use in Azure?](https://www.todaysoftmag.com/article/1260/what-messaging-queue-should-i-use-in-azure)
- [Comparison of Azure IoT Hub and Azure Event Hubs](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-compare-event-hubs)
- [Storage queues and Service Bus queues - compared and contrasted](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-azure-and-service-bus-queues-compared-contrasted)
- [Looking for clarity on Event Hubs vs Topics in Azure Service Bus](https://stackoverflow.com/questions/28183020/looking-for-clarity-on-event-hubs-vs-topics-in-azure-service-bus)
- [Azure Event Hubs vs Azure Messaging](http://microsoftintegration.guru/2015/03/03/azure-event-hubs-vs-azure-messaging/)

### [Azure Storage Queues](https://azure.microsoft.com/en-us/services/storage/queues/)
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/storage/queues/)

### [Azure Service Bus Queues](https://azure.microsoft.com/en-us/services/service-bus/)
- [Getting started](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dotnet-get-started-with-queues)
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/service-bus/)

### [Azure Service Bus Topics](https://azure.microsoft.com/en-us/services/service-bus/)
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/service-bus/)

### [Azure Event Hubs](https://azure.microsoft.com/en-us/services/event-hubs/)
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/event-hubs/)

### [Azure IoT Hub](https://azure.microsoft.com/en-us/services/iot-hub/)
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/iot-hub/)

### Azure Notification Hubs
Mobile push notifications

- [Microsoft Azure - Azure Notification Hubs: Best Practices for Managing Devices](https://msdn.microsoft.com/en-us/magazine/dn948105.aspx)
- [Azure Notification Hubs - Should I save the device token in my server?](https://stackoverflow.com/questions/29679529/azure-notification-hubs-should-i-save-the-device-token-in-my-server)
- [Push notification flow with Azure Notification Hubs](https://dzimchuk.net/push-notification-flow-with-azure-notification-hubs/)
- [Azure Notification Hubs Notify Users for Android with .NET backend](https://docs.microsoft.com/en-us/azure/notification-hubs/notification-hubs-aspnet-backend-gcm-android-push-to-user-google-notification)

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