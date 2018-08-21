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
            // Listen for subscribe requests...
            // - The handler must return an IDisposable object (gets disposed when the channel is unsubscribed)
            // - The handler can push data to the client by calling channel.Queue()
            channelServer.OnSubscribe("todos", (vars, channel) => {
                return database.CreateAndStartDynamicView("todo", dataEventTransaction => channel.Queue(dataEventTransaction));
            });
            channelServer.Start();
        }
    }
}
```
