Dynamic views allow receiving both the initial data and data change events when the data changes.

```cs
// Create a DynamicViewSet that simply prints all data events to the console
using (DynamicViewSet dynamicViewSet = database.CreateDynamicViewSet(
	dataEventTransaction => Console.WriteLine(dataEventTransaction)
) {
	// Create dynamic view for all employees in department
	dynamicViewSet.CreateDynamicView("employee", new {
		department_id = "123"
	});

	// Create dynamic view for all resources in department
	dynamicViewSet.CreateDynamicView("resource", new {
		department_id = "123"
	});

	// This will cause each DynamicView above to execute
	// and all the initial data in each DynamicView to be
	// echoed to the console in a single DataEventTransaction
	dynamicViewSet.Start();

	// This will cause a new DataEventTransaction with a single
	// INSERT event to be echoed to the console
	database.InsertAndCommitAsync("employee", new {
		name = "Joe Smith",
	});
}
```