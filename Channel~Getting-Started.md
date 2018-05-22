# Overview

*Butterfly.Core.Channel* is normally used with the other Butterfly packages to create a complete backend for Single Page Applications; however, *Butterfly.Core.Channel* can also be used by itself to provide a mechanism for a server to push data to a client.

# Installing

Install NuGet packages...

```
nuget install Butterfly.Core

# If you want an EmbedIO implementation of Butterfly.Core.Channel
nuget install Butterfly.EmbedIO
```

# Sample Code

```cs
using Butterfly.EmbedIO;

namespace ConsoleApp3 {
    class Program {
        static void Main(string[] args) {
            // Listen for WebSocket requests on port 8000 and path /listen
            var channelServer = new EmbedIOChannelServer(new Unosquare.Labs.EmbedIO.WebServer(8000));
            var channelRoute = channelServer.RegisterRoute("/listen");

            // When a client subscribes to test-subscription, send back "Hello World"
            channelRoute.RegisterChannel(
                "test-subscription", 
                handler: (vars, channel) => {
                    channel.Queue("Custom Message Type", "Hello World");
                    return null;
                }
            );
        }
    }
}
```
# API Documentation

See the [API Documentation](https://firesharkstudios.github.io/Butterfly-SPA-Server/Butterfly.Core#butterflycorechannel-namespace) for more details