# Installing

Install NuGet packages...

```
# Includes an in memory database implementation of Butterfly.Core.Database
nuget install Butterfly.Core

# If you want a MySql implementation of Butterfly.Core.Database
nuget install Butterfly.MySql
```

# Sample

```cs
IDatabase database = new Butterfly.Core.Database.Memory.MemoryDatabase();
var records = database.SelectRowsAsync
```