## Run gulp task during Visual Studio publish

- `npm install -g gulp-cli`
- Create FileSystem publishing profile, called Deploy (Deploy.pubxml)
- Install MSBuild.Gulp NuGet package
- Add the following to Deploy.pubxml (App/Properties/PublishProfiles/Deploy.pubxml).  Be sure to update MSBuild.Gulp and MSBuild.Node version/folders and `publishUrl` property

```xml
﻿<?xml version="1.0" encoding="utf-8"?>
<!--
This file is used by the publish/package process of your Web project. You can customize the behavior of this process
by editing this MSBuild file. In order to learn more about this please visit http://go.microsoft.com/fwlink/?LinkID=208121. 
-->
<Project ToolsVersion="4.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <Import Project="..\..\..\packages\MSBuild.Gulp.0.5.1\build\MSBuild.Gulp.props" Condition="Exists('..\..\..\packages\MSBuild.Gulp.0.5.1\build\MSBuild.Gulp.props')" />
  <Import Project="..\..\..\packages\MSBuild.Node.0.5.1\build\MSBuild.Node.props" Condition="Exists('..\..\..\packages\MSBuild.Node.0.5.1\build\MSBuild.Node.props')" />

  <PropertyGroup>
    <WebPublishMethod>FileSystem</WebPublishMethod>
    <LastUsedBuildConfiguration>Release</LastUsedBuildConfiguration>
    <LastUsedPlatform>Any CPU</LastUsedPlatform>
    <SiteUrlToLaunchAfterPublish />
    <LaunchSiteAfterPublish>True</LaunchSiteAfterPublish>
    <ExcludeApp_Data>False</ExcludeApp_Data>
    <publishUrl>C:\SOME_DIRECTORY</publishUrl>
    <DeleteExistingFiles>True</DeleteExistingFiles>
  </PropertyGroup>
	
  <Target Name="CustomCollectFiles">
	<ItemGroup>
      <_CustomFiles Include="dist\**\*" />
      <FilesForPackagingFromProject Include="%(_CustomFiles.Identity)">
        <DestinationRelativePath>dist\%(RecursiveDir)%(Filename)%(Extension)</DestinationRelativePath>
      </FilesForPackagingFromProject>
    </ItemGroup>
  </Target>

  <PropertyGroup>
    <CopyAllFilesToSingleFolderForPackageDependsOn>
      CustomCollectFiles;
      $(CopyAllFilesToSingleFolderForPackageDependsOn);
    </CopyAllFilesToSingleFolderForPackageDependsOn>

    <CopyAllFilesToSingleFolderForMsdeployDependsOn>
      CustomCollectFiles;
      $(CopyAllFilesToSingleFolderForPackageDependsOn);
    </CopyAllFilesToSingleFolderForMsdeployDependsOn>
  </PropertyGroup>

  <Import Project="..\..\..\packages\MSBuild.Gulp.0.5.1\build\MSBuild.Node.targets" Condition="Exists('..\..\..\packages\MSBuild.Gulp.0.5.1\build\MSBuild.Node.targets')" />
  <Import Project="..\..\..\packages\MSBuild.Gulp.0.5.1\build\MSBuild.Gulp.targets" Condition="Exists('..\..\..\packages\MSBuild.Gulp.0.5.1\build\MSBuild.Gulp.targets')" />
  <PropertyGroup>
    <GulpBuildTask>build</GulpBuildTask>	
  </PropertyGroup>
</Project>
```

Will dynamically include `dist` directory files