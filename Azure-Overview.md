## IaaS / PaaS
- IaaS - VMs
- PaaS - App Service

## Portal
- Blades / side scrolling
- Links not always hierarchal, confusing deep linking at first
- Favoriting services
- Dashboards (pinning)
- Directory
  - Subscriptions
    - Resource Groups
      - Resources

## App Service (formally Web App)
- [Visual Studio Dev Essentials](https://my.visualstudio.com)
  - $150/month per developer
- [Discount for MSDN accounts](https://azure.microsoft.com/en-us/pricing/member-offers/msdn-benefits-details/)
- App Service Plan (server)
- Scale up / Scale out
- Kudu (`*.scm.azurewebsites.net`)
  - command prompt, environment variables, customize deployment script, ...
- Visual Studio Integration (Cloud Explorer)
- Deployments
  - Publishing Profile (VS)
  - Github (webhook)
  - Local git (heroku-style)
  - FTP
  - VSTS deployment
- Web App On Linux
  - Uses Docker
- App Service Environment
  - Premium tier
  - Virtual Network support / Private hosting

## WebJobs SDK
- Built upon App Service
- Useful for long running or time-based jobs

## Azure Functions
- Event driven - HTTP/Webhook, Message (Storage Queue, Service Bus, Event Hub, ...), Timer, Blob/File upload
  - Github hooks, IFTTT, scheduled jobs, background jobs, notifications (email, sms, push)
  - Sendgrid, Twilio
- Built upon WebJobs SDK
- Support C#, Node, Python, PHP, Bash, any executable format
- Pricing
  - Pay per execution ($0.20 per million executions, $0.000016 per GB-s).
    - Free: 1 million executions, 400,000 GB-s
  - or run on an App Service Plan

## Azure Container Service
- Docker Swarm, DCOS, Kubernetes
- Container Registry
- See also: Service Fabric, App Service on Linux

## Services
- [[Storage|Azure-Storage]] - Blobs, Disks, Files, Queues, Tables
  - Azure Storage Explorer, `net use`, cli
- [[Databases|Azure-Databases]] - SQL Server, MySQL, Postgres, CosmosDB, MongoDB, Redis
- [[Messaging & Queues|Azure-Messaging-&-Queues]] - Storage Queues, Service Bus, Notification Hub, IoT Hub
- [Comparison](https://docs.google.com/spreadsheets/d/10rxl9pz4AXRZ0VYEtCEsRuwHTs1CIf6iQCOxANwWXjI/edit#gid=0)

## Azure Active Directory

## Monitoring
- Metrics and Alerts
- Application Insights
  - Alerts, reports, Google Analytics features
  - Dependencies between services
  - Search interface
- Log Analytics
- New Relic APM

## Virtual Machines
- Availability sets
- IOPS per disk

## Visual Studio
- Cloud Explorer panel
  - Files
  - Logs
- Remote Debugger / Snapshot Debugger

## CLI
- `azure` / `az`
- `func`

## Networking
- Virtual Networks
- Site to Site VPN
- ExpressRoute

## Azure Marketplace
- Typically supports billing to subscription (ex. Sendgrid) which makes it convenient, although some do not (Twilio)

## Visual Studio Team Services (VSTS)

## Other
- [Regions](https://azure.microsoft.com/en-us/regions/?v=17.23h)
  - Azure Gov
- Azure CDN
- Azure Batch
- Azure Scheduler
- Performance / Load Tests
- Microsoft Flow (IFTTT)
- Traffic Manager
- Cloud Shell
- API Management - track usages, protect against abuse
- IoT Hub

## Architecture Options
- Use App Service
  - With managed database service (SQL Database, Azure Database for MySQL, CosmosDB, ...)
  - With MySQL in App (no additional cost, not great for production use cases)
- Use standard VM with configured image, or setup from scratch
- Use Container Service to run containers for Web, Database, etc (or in conjunction with a database service, for example)
