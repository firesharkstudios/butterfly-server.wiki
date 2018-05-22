# Overview

*Butterfly.Core.WebApi* is normally used with the other Butterfly packages to create a complete backend for Single Page Applications; however, *Butterfly.Core.WebApi* can also be used by itself to define a RESTful API.

# Installing

Install NuGet packages...

```
# Includes an in memory database implementation of Butterfly.Core.Database
nuget install Butterfly.Core

# If you want a MySql implementation of Butterfly.Core.Database
nuget install Butterfly.EmbedIO
```

# Sample Code

```cs
using System.Diagnostics;

using Butterfly.Core.Util;
using Butterfly.EmbedIO;

using Dict = System.Collections.Generic.Dictionary<string, object>;

namespace ConsoleApp1 {
    class Program {
        static void Main(string[] args) {
            // Listen for HTTP requests on port 8000
            var webApiServer = new EmbedIOWebApiServer(new Unosquare.Labs.EmbedIO.WebServer(8000));

            // Define a handler for POST requests to /api/to-do/insert
            webApiServer.OnPost($"/api/to-do/insert", async (req, res) => {
                var todo = await req.ParseAsJsonAsync<Dict>();
                Debug.WriteLine($"/api/to-do/insert:todo={todo.ToString(":", "\n")}");
            });

            // Define a handler for POST requests to /api/to-do/update
            webApiServer.OnPost($"/api/to-do/update", async (req, res) => {
                var todo = await req.ParseAsJsonAsync<Dict>();
                Debug.WriteLine($"/api/to-do/update:todo={todo.ToString(":", "\n")}");
            });

            // Define a handler for POST requests to /api/to-do/delete
            webApiServer.OnPost($"/api/to-do/delete", async (req, res) => {
                var id = await req.ParseAsJsonAsync<string>();
                Debug.WriteLine($"/api/to-do/delete:id={id}");
            });
        }
    }
}
```
# API Documentation

See [here](https://firesharkstudios.github.io/Butterfly-SPA-Server/Butterfly.Core#butterflycorewebapi-namespace)