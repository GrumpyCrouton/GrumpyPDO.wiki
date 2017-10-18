# Background

Obviously, manipulating your data in your database is an important part of your everyday use of GrumpyPDO. Luckily, this is also very simple.

## What is DML?

DML stands for Data Manipulation Language. The SQL statements that are in the DML class are INSERT, UPDATE and DELETE.

# DML Queries

We are going to assume that you already have GrumpyPDO set up and have the class initialized to the variable `$db`.

## Basics

All DML queries are done pretty similarly.

### Insert

```
$db->run("INSERT INTO table (first_name, last_name) VALUES (?, ?)", array("John", "Doe"));
```

As you can see in the above code example, you can define a variable in a query with a question mark, and then as the 2nd parameter of the `run()` function, you pass an array of variables that are in the order that they should be inside the query. GrumpyPDO will automatically parameterize the query which will help you avoid SQL Injection.

You can also use named variables in your array, if you would like a little bit more control of where the variables go according to the query.

```
$db->run("INSERT INTO table (first_name, last_name) VALUES (:first, :last)", array("first"=> "John", "last" => "Doe"));
```

Keep in mind you could generate this array elsewhere on the page and just pass a variable to the `run()` method, you could also use PHP's shorthand syntax for arrays.

```
$variables = ["John", "Doe"];
$db->run("INSERT INTO table (first_name, last_name) VALUES (:first, :last)", $variables);
```

You can mix and match any of these methods that you would like.

### Updating and Deleting

Updating and deleting is very similar to inserting. In fact, the only difference is the query itself.

Updating:
```
$variables = ["John", 1];
$db->run("UPDATE table SET fname=? WHERE uid=?", $variables);
```

Deleting:
```
$db->run("DELETE FROM table WHERE uid=?", [1]);
```

### results

The result from any of the above queries will be the same. GrumpyPDO will return the object that would have been returned from PDO, so you can still work with the data after the query has completed if you want to. For example, if you want to `DELETE` all rows that have the value of "John" in the column of "fname", and you also want to count the amount of rows affected by the delete, you could do the following:

```
$variables = ["John"];
$stmt = $db->run("DELETE FROM table WHERE fname=?", $variables);
echo $stmt->rowCount();
```

## Getting a little more advanced

> But Grumpy, what if I have multiple rows I want to add at one time? Will your class allow me to do this?

Yes, it will!

With normal PDO, you would normally `prepare()` a statement, then do multiple `execute()` statements for each set of data that you wanted to manipulate. GrumpyPDO makes this easier, as it is still a single line solution.

Let's say you have a table named `users`, where you have a uid, first_name, and last_name.

You have 3 new people that you want to add to the table, but it is wasteful to call `run()` multiple times in a row, because that will have to `prepare()` every query and pass the variables, meaning this will be at least 2 database calls for every single row you want to add.

With GrumpyPDO, you can make a multi-dimensional array that holds the values for every row you want to add. This makes it so the query is prepared only once, and then each set of data is executed separately. So, instead of 6 database calls for 3 sets of data, you do 4 database calls (1 per data execution, and 1 prepare).

This is a really big deal, especially when you get into much higher amounts of data manipulation. Consider wanting to add 100 new rows to your table. Calling `run()` that many times would result in 200 database calls, but using this multi-dimensional method, it would only be 101 database calls.

Let me show you can example.

```
$insert = [
	0 => [
		0 => "Kenneth",
		1 => "Thomas"
	],
	1 => [
		0 => "Donald",
		1 => "Turner"
	],
	2 => [
		0 => "Rebecca",
		1 => "White"
	],
];

$db->run("INSERT INTO test (first_name, last_name) VALUES (?,?)", $insert);
//OR
$db->multi("INSERT INTO test (first_name, last_name) VALUES (?,?)", $insert);
```

The above example will insert 3 new rows, while only preparing the query once and sending all of the data separately.

### Results

The results of the function return slightly differently than when you pass only 1 set of variables. If you pass multiple sets of variables, PDO will never return any of the actual results, so GrumpyPDO always returns the amount of rows affected by the query. The above example would return `3`, as 3 rows would have been inserted.