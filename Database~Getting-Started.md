# Overview

*Butterfly.Core.Database* is normally used with the other Butterfly packages to create a complete backend for Single Page Applications; however, *Butterfly.Core.Database* can also be used by itself to select data, change data, and listen for changes in data.

# Installing

Install NuGet packages...

```
# Includes an in memory database implementation of Butterfly.Core.Database
nuget install Butterfly.Core

# If you want a MySql implementation of Butterfly.Core.Database
nuget install Butterfly.MySql
```

# Sample Code

```cs
using System;
using System.Diagnostics;
using System.Linq;
using System.Reflection;
using System.Threading.Tasks;

using Butterfly.Core.Database;
using Butterfly.Core.Util;

using Dict = System.Collections.Generic.Dictionary<string, object>;

namespace ConsoleApp1 {
    class Program {
        static async Task Main(string[] args) {
            // Create database instance
            IDatabase database = await CreateMemoryDatabase();
            //IDatabase database = CreateMySqlDatabase();

            // Setup default and override values
            database.SetDefaultValue("id", 
                tableName => $"{tableName.Abbreviate()}_{Guid.NewGuid().ToString()}"
            );
            database.SetDefaultValue("created_at", 
                tableName => DateTime.Now.ToUnixTimestamp()
            );
            database.SetOverrideValue("updated_at", 
                tableName => DateTime.Now.ToUnixTimestamp()
            );

            // Insert a new employee
            string employeeId = await database.InsertAndCommitAsync<string>(
                "employee", 
                new {
                    name = "Jim Smith"
                }
            );

            // Retrieve a list of employees and print each to console like...
            //     employee = id:e_ba8704e3-d18c-49a5-b98c-2d39adeaa7f0
            //     name:Jim Smith
            //     created_at: 1526989617
            //     updated_at: 1526989617
            Dict[] employees = await database.SelectRowsAsync("employee");
            foreach (var employee in employees) {                
                Debug.WriteLine($"employee={employee.ToString(":","\n")}");
            }
        }

        // A MemoryDatabase has no persistnce and must be created each run
        //
        // This assumes a db.sql file containing...
        //
        //      CREATE TABLE employee (
        //          id VARCHAR(50) NOT NULL,
        //          name VARCHAR(255) NOT NULL,
        //          created_at INT NOT NULL,
        //          updated_at INT NOT NULL,
        //          PRIMARY KEY(id)
        //      );
        //
        // This db.sql should be included in the project and have 
        // Build Action set to Embedded Resource
        //
        static async Task<IDatabase> CreateMemoryDatabase() {
            IDatabase database = new Butterfly.Core.Database.Memory.MemoryDatabase();
            await database.CreateFromResourceFileAsync(Assembly.GetExecutingAssembly(), "ConsoleApp1.db.sql");
            return database;
        }

        // A MySqlDatabase instance will use the provided connect string
        // to connect to the MySQL database and read the existing schema 
        // from the database.  Execute this once on the database...
        //
        //      CREATE TABLE employee (
        //          id VARCHAR(50) NOT NULL,
        //          name VARCHAR(255) NOT NULL,
        //          created_at INT NOT NULL,
        //          updated_at INT NOT NULL,
        //          PRIMARY KEY(id)
        //      );
        static IDatabase CreateMySqlDatabase() {
            return new Butterfly.MySql.MySqlDatabase("Server=127.0.0.1;Uid=test;Pwd=test!123;Database=test");
        }
    }
}
```
# API Documentation

See [here](https://firesharkstudios.github.io/Butterfly-SPA-Server/Butterfly.Core#butterflycoredatabase-namespace)