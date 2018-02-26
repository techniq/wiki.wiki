# Visual Studio Team Services

## Documentation
- [Variables](https://www.visualstudio.com/en-us/docs/build/concepts/definitions/release/variables#default-variables)
  - [Define and modify your variables in a script](https://docs.microsoft.com/en-us/vsts/build-release/concepts/definitions/release/variables?tabs=batch#set-in-script)
    - Set `PackageVersion` variable from `package.json` version
      - Write-Host "##vso[task.setvariable variable=PackageVersion]$((Get-Content -Raw -Path package.json | ConvertFrom-Json).version)"
- [Logging commands](https://github.com/Microsoft/vsts-tasks/blob/master/docs/authoring/commands.md)

## Pipelines
- [Private](https://marketplace.visualstudio.com/items?itemName=ms.build-release-private-pipelines)
  - Install agent software supplied by Microsoft on machines that you run and manage
  - $15/month
  - [Setting up a Private Build Agent in Visual Studio Team Services](http://www.nullfactory.net/2016/11/setting-up-a-private-build-agent-in-visual-studio-team-services/)
  - [docker image](https://hub.docker.com/r/microsoft/vsts-agent/)
- [Hosted](https://marketplace.visualstudio.com/items?itemName=ms.build-release-hosted-pipelines)
  - Uses a pool of agents managed by Microsoft. Microsoft is responsible for patching and updating these machines
  - $40/month
  - [Software installed](https://www.visualstudio.com/en-us/docs/build/concepts/agents/hosted#software)

## Package Management
- [Overview](https://docs.microsoft.com/en-us/vsts/package/)
- [Communicate package quality with release views](https://docs.microsoft.com/en-us/vsts/package/feeds/views)

## Entity Framework Migrations
- [EF Code First Migrations Deployment to an Azure Cloud Service](https://blogs.msdn.microsoft.com/webdev/2014/04/08/ef-code-first-migrations-deployment-to-an-azure-cloud-service/)
- [How can I run Entity Framework's migrate.exe from Visual Studio Online?](http://stackoverflow.com/questions/35107531/how-can-i-run-entity-frameworks-migrate-exe-from-visual-studio-online)
- [Executing Entity Framework migrations from VSTS Release Management](https://geeks.ms/lfraile/2016/10/29/im-back-executing-entity-framework-migrations-from-vsts-release-management/)
- https://marketplace.visualstudio.com/items?itemName=tobania.EntityFrameworkMigrations
- https://marketplace.visualstudio.com/items?itemName=westpeaksconsulting.ef6-tasks

## Examples
```
/p:DeployOnBuild=true /p:PublishProfile="rounding-dev - Web Deploy" /p:WebPublishMethod=Package /p:PackageAsSingleFile=true /p:SkipInvalidConfigurations=true /p:PackageLocation="$(build.artifactstagingdirectory)\\"
```