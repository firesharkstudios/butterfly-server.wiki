# Selecting Data

## Select Parameters

Call *IDatabase.SelectRowsAsync()* with alternative values for the *sql* parameter and alternative values for the *vars* parameter...

```cs
var sql1 = "employee"; // SELECT statement is auto generated
var sql2 = "SELECT * FROM employee"; // WHERE statement is auto generated 
var sql3 = "SELECT * FROM employee WHERE id=@id"; // Specify exact SELECT statement

var vars1 = "123"; // Can specify just the primary key value
var vars2 = new { id = "123" }; // Can specify parameters using an anonymous type
var vars3 = new Dictionary<string, object> { { "id", "123" } }; // Can specify parameters using a Dictionary
 
// Any combination of sql1/sql2/sql3 and vars1/vars2/vars3 would yield identical results
Dictionary<string, object>[] rows = await database.SelectAsync(sql1, vars1);
```
## Select Variants

Retrieve multiple rows, a single row, or a single value...

```cs
// Retrieve multiple rows
Dictionary<string, object>[] rows = await database.SelectRowsAsync("SELECT * FROM employee");

// Retrieve a single row 
Dictionary<string, object> row = await database.SelectRowAsync("SELECT * FROM employee", "123")

// Retrieve a single value
string name = await database.SelectValueAsync<string>("SELECT name FROM employee", "123")
```
## Smart WHERE Clauses

The WHERE clause will be auto-generated or rewritten in specific scenarios...

```cs
// Executes WHERE department_id = '123'
Dictionary<string, object>[] rows = await database.SelectRowsAsync("employee", new {
	department_id = "123"
});

// Executes WHERE department_id IS NULL
Dictionary<string, object>[] rows = await database.SelectRowsAsync("employee", new {
	department_id = (string)null
});

// Executes WHERE department_id IS NOT NULL
Dictionary<string, object>[] rows = await database.SelectRowsAsync(
	"SELECT * employee WHERE department_id!=@did", 
	new {
		did = (string)null
	}
);

// Executes WHERE department_id IN ('123', '456')
Dictionary<string, object>[] rows = await database.SelectRowsAsync("employee", new {
	department_id = new string[] { "123", "456"}
});

// Executes WHERE department_id NOT IN ('123', '456')
Dictionary<string, object>[] rows = await database.SelectRowsAsync(
	"SELECT * employee WHERE department_id!=@did", 
	new {
		did = new string[] { "123", "456"}
	}
);

```

# Modifying Data

## Executing Atomic Inserts, Updates, and Deletes

```cs
// Execute a single INSERT and return the value of the primary key
string id = database.InsertAndCommitAsync<string>("employee", new {
	first_name = "Jim",
	last_name = "Smith",
	balance = 0.0f,
});

// Assuming the employee table has a unique index on the id field, 
// this updates the balance field on the matching record
database.UpdateAndCommitAsync<string>("employee", new {
	id = "123",
	balance = 0.0f,
});

// Assuming the employee table has a unique index on the id field, 
// this deletes the matching record
database.DeleteAndCommitAsync<string>("employee", "123");

```
## Executing Transactions

```cs
// If either INSERT fails, neither INSERT will be saved
using (ITransaction transaction = await database.BeginTransactionAsync()) {
	string departmentId = transaction.InsertAsync<string>("department", new {
		name = "Sales"
	});
	string employeeId = transaction.InsertAsync<string>("employee", new {
		name = "Jim Smith",
		department_id = departmentId,
	});
	await transaction.CommitAsync();
}
```
## Synchronizing Data

Use *ITransaction.SynchronizeAsync* to determine the right INSERT, UPDATE, and DELETE statements to synchronize two collections (often to synchronize an existing set of records to match a new set of records)...

```cs
// Assumes an *article_tag* table with an *article_id* and *tag_name* fields
public async Task SynchronizeTag(string articleId, string[] newTagNames) {
	// First, create the existingRecords from the database
	Dict[] existingRecords = database.SelectRowsAsync(
		@"SELECT article_id, tag_name 
		FROM article_tag 
		WHERE article_id=@articleId",
		new {
			articleId
		}
	);

	// Next, create the newRecords collection from the newTagNames parameter
	Dict[] newRecords = newTagNames.Select(x => new Dictionary<string, object> {
		{ "article_id", articleId },
		{ "tag_name", x },
	});

	// Now, execute the right INSERT, UPDATE, and DELETE statements to make
	// the newRecords collection match the existingRecords collection
	using (ITransaction transaction = database.BeginTransactionAsync()) {
		bool changed = await transaction.SynchronizeAsync(
			"article_tag", 
			existingRecords, 
			newRecords, 
			existingRecord => new Dictionary<string, object> {
				article_id = existingRecord.GetAs("article_id", (string)null),
				tag_name = existingRecord.GetAs("tag_name", (string)null),
			},
		);
	}
}
```

