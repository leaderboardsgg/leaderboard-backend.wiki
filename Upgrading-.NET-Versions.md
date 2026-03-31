Basically:
1. Follow [the official docs page](https://learn.microsoft.com/en-us/dotnet/core/install/upgrade) to:
    1. Upgrade your own .NET version in your machine
    1. Upgrade both `<TargetFramework>`s in `LeaderboardBackend.csproj` and `LeaderboardBackend.Test.csproj`
    1. Upgrade `version` in `global.json`
1. Also upgrade all tools via `dotnet tool update <name>`
    - You can see all tools we've got via `dotnet tool list`
1. And upgrade any relevant dependencies via `dotnet package update <Package.Reference.In.Csproj>`
    - E.g. `dotnet package update Swashbuckle.AspNetCore.Swagger`