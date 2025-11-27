# Release using pipeline over master

1. Create a new PR, and bump version in the below files:

> * Src\Tools\LightIngestTool\Microsoft.Azure.Kusto.LightIngest.nuspec
> * Src\Client\Kusto.Packages\LightIngest\LightIngest.csproj
> * Src\Tools\LightIngest\Properties\AssemblyInfo.cs

2. In `Microsoft.Azure.Kusto.LightIngest.nuspec`, update the release notes for the current version
3. Complete the PR
4. Wait for the version-bump PR gets to _master_ branch
5. Wait for the code to reach this repo, or manually run [Azure-Kusto-Service-Publish-To-Open-Source-Tools
](https://msazure.visualstudio.com/One/_build?definitionId=320514&_a=summary)
6. Navigate to [Azure-Kusto-Service-Official-KustoTools-OB](https://msazure.visualstudio.com/One/_build?definitionId=280323&_a=summary)
7. Click on _Run pipeline_
8. Select both _LightIngest_Nuget_ and _LightIngest_Github_Release_
9. You can optionally release the tools SDK ask welk by selecting _KustoTools_Nuget_
10. Click _Next_, then click _Run_

> Note!
> Consider if want to include Kusto Tools in the release as well.

***

# How to build for debug

https://github.com/Azure/Kusto-Lightingest/wiki/Create-standalone-application-locally