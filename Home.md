Release using pipeline over master, make sure its included with new versions PR.
Bump versions in:

Src\Tools\LightIngestTool\Microsoft.Azure.Kusto.LightIngest.nuspec

Src\Client\Kusto.Packages\LightIngest\LightIngest.csproj

Src\Tools\LightIngest\Properties\AssemblyInfo.cs

Before release wait for the code to reach this repo, make sure to release both nuget and standalone app with same new version.

How to build for debug: https://github.com/Azure/Kusto-Lightingest/wiki/Create-standalone-application-locally
