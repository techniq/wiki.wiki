## Virtual Machines
- [Sizes for Windows virtual machines in Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/sizes)
- [Sizing & Pricing Virtual Machines in Azure](https://vincentlauzon.com/2017/03/29/sizing-pricing-virtual-machines-in-azure/)
- http://azureprice.net/

## App Service
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/)
- [Sandbox](https://github.com/projectkudu/kudu/wiki/Azure-Web-App-sandbox)

### Node
- [Specifying a Node.js version in an Azure application](https://docs.microsoft.com/en-us/azure/nodejs-specify-node-version-azure-apps)

### Deploying
- [Deploying create-react-app on Microsoft Azure](https://medium.com/@to_pe/deploying-create-react-app-on-microsoft-azure-c0f6686a4321)
- [How to get a React.js app running on Azure App Services?](https://stackoverflow.com/questions/41677900/how-to-get-a-react-js-app-running-on-azure-app-services)
- [Host create react app on azure](https://medium.com/@strid/host-create-react-app-on-azure-986bc40d5bf2)
  - [Deploy static create-react-app site to Azure AppService](https://github.com/ulrikstrid/azure-appservice-static)
- [Deploying a Create React App project to Azure with VSTS Build and Release](https://sethreid.co.nz/deploying-create-react-app-project-azure-vsts-build-release/)

#### Deployment slots
- [Set up staging environments in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service-web/web-sites-staged-publishing)
- [Azure web app deployment slots and testing in production](https://ppolyzos.com/2016/10/09/azure-web-app-deployment-slots-and-testing-in-production/)
- [Why Azure Deployment Slots are Awesome and How to Use Them](https://stackify.com/azure-deployment-slots/)

### Multiple regions
- [Run a web application in multiple regions](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/managed-web-app/multi-region-web-app)
- [Configuring a custom domain name for a web app in Azure App Service using Traffic Manager](https://docs.microsoft.com/en-us/azure/app-service-web/web-sites-traffic-manager-custom-domain-name?toc=%2fazure%2fapp-service%2ftoc.json)
- [Geo Distributed Scale with App Service Environments](https://docs.microsoft.com/en-us/azure/app-service-web/app-service-app-service-environment-geo-distributed-scale)
- [Cloud Power: How to scale Azure Websites globally with Traffic Manager](https://www.hanselman.com/blog/CloudPowerHowToScaleAzureWebsitesGloballyWithTrafficManager.aspx)

### SSL
- https://github.com/sjkp/letsencrypt-siteextension
- [The complete guide to loading a free SSL certificate into an Azure website](https://www.troyhunt.com/the-complete-guide-to-loading-free-ssl/)

### WebSockets
- [Create a Node.js chat application with Socket.IO in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service-web/web-sites-nodejs-chat-app-socketio)
- [Enabling Websockets for Socket.io Node apps on Microsoft Azure](https://www.hanselman.com/blog/EnablingWebsocketsForSocketioNodeAppsOnMicrosoftAzure.aspx)

### App Service Environments
- [Introduction to App Service Environment](https://docs.microsoft.com/en-us/azure/app-service-web/app-service-app-service-environment-intro)
- [The New Azure App Service Environment](https://msdn.microsoft.com/en-us/magazine/mt797651.aspx)

## WebJobs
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
- [Azure WebJobs are awesome and you should start using them right now!](https://www.troyhunt.com/azure-webjobs-are-awesome-and-you/)
- [A simple sample application showing Azure WebJobs SDK running as a dotnet core 2.0 app](https://github.com/christopheranderson/azure-webjobs-dotnet-core-sample)

## Azure Functions and WebJobs
- [Choose between Flow, Logic Apps, Functions, and WebJobs](https://docs.microsoft.com/en-us/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs)
- [Azure Webjobs vs Azure Functions : How to choose](http://stackoverflow.com/questions/36610952/azure-webjobs-vs-azure-functions-how-to-choose)

## Azure Functions
### Overview
- Built upon WebJobs SDK 
- Can be serverless (pay per execution) or ran on a specific App Service plan (manual scale)
- [Azure Functions Challenge](https://functionschallenge.azure.com/)

### Articles
- [Go serverless for the enterprise with Microsoft Azure Functions](https://www.youtube.com/watch?v=8x5sBBUP6pM)
- [A Step-by-Step Guide to Creating Functions Within Azure’s IoT Hub](https://www.10thmagnitude.com/tech-blog/step-step-guide-creating-functions-within-azures-iot-hub/)
- [Schedule code execution with Azure Functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer)
-[How can I use NuGet packages in my Azure Functions?](https://stackoverflow.com/questions/36411536/how-can-i-use-nuget-packages-in-my-azure-functions)
- [Deploying Visual Studio 2017 Function Projects with VSTS](https://blogs.msdn.microsoft.com/appserviceteam/2017/06/01/deploying-visual-studio-2017-function-projects-with-vsts/)
- [Azure Functions - Entity Framework](https://social.technet.microsoft.com/wiki/contents/articles/37625.azure-functions-entity-framework.aspx)

### Routing / static content
- https://github.com/yvele/azure-function-express
- [Serving Static Files from Azure Functions](http://anthonychu.ca/post/azure-functions-static-file-server/)
- https://stackoverflow.com/questions/39430279/how-can-i-do-routing-in-azure-functions

### Reference
- [Azure Functions C# developer reference](https://docs.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp)
- [Azure Functions JavaScript developer guide](https://docs.microsoft.com/en-us/azure/azure-functions/functions-reference-node)

### Examples
- http://functionlibrary.azurewebsites.net/
- [Running Scheduled Executables in Azure Functions](http://anthonychu.ca/post/azure-functions-scheduled-executables/)
- [Try Azure Functions](https://functions.azure.com/try)

### Other
- https://github.com/martinpeck/azure-function-with-secrets
- [Azure Functions v2 Now Uses ASP.NET Core Configuration and No Longer Supports ConfigurationManager](https://blog.jongallant.com/2018/01/azure-function-config/)
- `FUNCTIONS_EXTENSION_VERSION=beta`
- https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-localfunc 
- https://github.com/Microsoft/vs4mac-labs/tree/master/Azure-Functions/Getting-Started
- https://blogs.msdn.microsoft.com/appserviceteam/2017/09/25/develop-azure-functions-on-any-platform/

## [Azure Scheduler](https://azure.microsoft.com/en-us/services/scheduler/)
- [Docs](https://docs.microsoft.com/en-us/azure/scheduler/)