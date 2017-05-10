# Visual Studio Team Services

## Pipelines
- [Private](https://marketplace.visualstudio.com/items?itemName=ms.build-release-private-pipelines)
  - Install agent software supplied by Microsoft on machines that you run and manage
  - $15/month
- [Hosted](https://marketplace.visualstudio.com/items?itemName=ms.build-release-hosted-pipelines)
  - Uses a pool of agents managed by Microsoft. Microsoft is responsible for patching and updating these machines
  - $40/month


## Examples
```
/p:DeployOnBuild=true /p:PublishProfile="rounding-dev - Web Deploy" /p:WebPublishMethod=Package /p:PackageAsSingleFile=true /p:SkipInvalidConfigurations=true /p:PackageLocation="$(build.artifactstagingdirectory)\\"
```