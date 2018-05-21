# Atomic Inserts, Updates, and Deletes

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
# Transactions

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
# Synchronizing

Use *ITransaction.SynchronizeAsync* to determine the right INSERT, UPDATE, and DELETE statements to synchronize two collections...

```cs
// Assumes an article_tag table with article_id and tag_name fields
public async Task SynchronizeTag(string articleId, string[] tagNames) {
	// First, create the existingRecords from the database
	Dict[] existingRecords = database.SelectRowsAsync(
		@"SELECT article_id, tag_name 
		FROM article_tag 
		WHERE article_id=@articleId",
		new {
			articleId
		}
	);

	// Next, create the newRecords collection from the tagNames parameter
	Dict[] newRecords = tagNames.Select(x => new Dictionary<string, object> {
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
