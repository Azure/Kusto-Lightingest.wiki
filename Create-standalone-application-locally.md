#see build-nuget.cmd for reference

SET KUSTOROOT=C:\Users\ohbitton\source\repos\Azure-Kusto-Service

cd %KUSTOROOT%\Src\Client\Kusto.Packages

dotnet restore Kusto.Packages.sln /p:Configuration=Release /p:Platform="Any CPU"

dotnet msbuild Kusto.Packages.sln /p:Configuration=Release /p:Platform="Any CPU"

# here we chose net6.0

dotnet publish ".\LightIngest\LightIngest.csproj" --no-build --configuration Release --framework "net6.0" --output ..\..\..\bin\Release\Kustools-net6.0-LightIngest


#see build-tools.cmd for reference

cd %KUSTOROOT%\Src\Tools\LightIngestTool

%KUSTOROOT%\Tools\nuget\nuget.exe pack ./Microsoft.Azure.Kusto.LightIngest.nuspec -OutputDirectory "%KUSTOROOT%\bin\Release\Tools" -Properties "Rebuild=false;Configuration=Release;NugetPack=true"

cd %KUSTOROOT%\Src\Client\Kusto.Packages

# here we chose linux-x64

dotnet publish ".\LightIngest\LightIngest.csproj" --configuration Release -r linux-x64 --framework "net6.0" -p:PublishSingleFile=true --self-contained true --output "%KUSTOROOT%\bin\Release\Tools\net6.0\linux-x64"


