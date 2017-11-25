Client side...

- Static HTML, CSS, and Javascript files
- Use `butterfly.channel.js` to receive data from the server (WebSockets, long polling, etc)
- Use `butterfly.data.js` to map the data to your favorite data binding library (Vue, Angular, React, etc)
- Call your REST API to make data changes and to perform actions

Server side...

- Use `Butterfly.WebServer` and `Butterfly.Channel` namespaces to use your favorite HTTP server (IIS, Kestral, Nancy FX, Red Web Server, etc)
- Use `Butterfly.Database` namespace to use your favorite database (MySQL, Postgres, SQLite, etc) 
- Implement your REST API using `webServer.OnGet`, `webServer.OnPost`, etc.
- Send data to clients using `channelServer.Send`
- Listen for database changes using `database.OnNewCommittedTransaction`
