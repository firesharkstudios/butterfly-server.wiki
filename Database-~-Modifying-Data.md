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

# Default Values

Can be defined globally or per table...

```cs
// Add an id field to all INSERTs with values like at_58b5fff4-322b-4fe8-b45d-386dac7a79f9
// if INSERTing on an auth_token table
database.SetDefaultValue(
            "id", 
            tableName => $"{tableName.Abbreviate()}_{Guid.NewGuid().ToString()}"
);

// Add a created_at field to all INSERTS with the current time
database.SetDefaultValue("created_at", tableName => DateTime.Now.ToUnixTimestamp());
```

# Override Values

Can be defined globally or per table...

```cs
// Add a updated_at field to all INSERTs and UPDATEs with the current time
database.SetOverrideValue("updated_at", tableName => DateTime.Now.ToUnixTimestamp());
```

# Input Preprocessors

Can be defined globally or per table...

```cs
// Remap any DateTime values to UNIX timestamp format
database.AddInputPreprocessor(
            BaseDatabase.RemapTypeInputPreprocessor<DateTime>(dateTime => dateTime.ToUnixTimestamp())
);

// Remap any $NOW$ values to the current UNIX timestamp
database.AddInputPreprocessor(BaseDatabase.RemapTypeInputPreprocessor<string>(
            text => text=="$NOW$" ? DateTime.Now.ToUnixTimestamp().ToString() : text
));

// Remap any $UPDATE_AT$ values to be the same value as the updated_at field
database.AddInputPreprocessor(BaseDatabase.CopyFieldValue("$UPDATED_AT$", "updated_at"));
```