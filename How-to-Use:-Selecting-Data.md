# Manual Select Queries

For any query, you could choose to use the run() method. This method returns a PDOStatement Object, so you can interact with it like native PDO.

```
$output = $db->run("SELECT * FROM users WHERE type=?", ['admin']);
```

This is essentially the same as running `$pdo->query()` or `$pdo->prepare()` (depending on if you send any values with it or not) and executing the query at the same time, then returning the PDOStatement Object from that. This means you can use one of PDO's many [Fetch Modes](https://phpdelusions.net/pdo/fetch_modes) from there.

# Quick Queries

All of the following examples can accept up to 2 parameters. `$query` and `$values`.

- `$query` should be a parameterized query string using either anonymous placeholders or named placeholders.
- `$values` can either be nothing, an empty array, or a key value pair of values to pass to the query. Should reflect the placeholders placed in the query, including position when using anonymous placeholders.

| Method | Description | Example Usage |
|---|---|---|
| all() | Fetch all of the results from the database into a multidimensional array. | `$query = "SELECT * FROM users WHERE type=?"`<br> `$values = array('admin')` |
| row() | Fetch a singular row from the database in a flat array. | `$query = "SELECT * FROM users WHERE uid=?"`<br> `$values = array(4)` |
| cell() | Fetch a single cell from the database. Doesn't support multiple rows. | `$query = "SELECT name FROM users WHERE uid=?"`<br> `$values = array(4)` |
| column() | Fetch a single column from the database. Similar to cell(), except can have multiple rows. | `$query = "SELECT uid FROM users WHERE type=?"`<br> `$values = array('admin')`&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  |

## Example Output: all()
```
[
   {
      "uid":4,
      "name":"John Doe",
      "type":"Admin"
   },
   {
      "uid":2,
      "name":"John Baldwin",
      "type":"Admin"
   }
]
```

## Example Output: row()
```
{
  "uid":4,
  "name":"John Doe",
  "type":"Admin"
}
```

## Example Output: cell()
```
{
  "uid":4,
  "name":"John Doe",
  "type":"Admin"
}
```

## Example Output: column()
```
{2,4}
```