# Background

Now that you have [GrumpyPDO installed](https://github.com/GrumpyCrouton/GrumpyPDO/wiki/Page-Setup---PDO--VS-GrumpyPDO), you need to actually use it to fetch some data!

A lot of the time, you need to fetch many rows from your database. This wiki article is here to show you how to do that.


***

## Data Set

Table Name: **users**

| uid | fname | lname |
| --- | --- | --- |
| 1 | John | Doe |
| 2 | Jane | Doe |
| 3 | Oswald | Trackt |
| 4 | John | Baldwin |

### GrumpyPDO

Assuming you have already installed GrumpyPDO and initialized a database variable, you are ready to fetch some data! In this wiki, we are going to assume your database object is called `$db`, such as in the setup wiki.

I wrote this class going for simplicity. As such, it is very easy to use.

#### Query without any variables.

```
$stmt = $db->run("SELECT `fname`, `lname` FROM users")->fetchAll();
```

Or, as of V1.3, you can use this shorter syntax:

```
$stmt = $db->all("SELECT `fname`, `lname` FROM users");
```

Notice the statement chaining of `fetchAll()`? That is telling the object to return all of the rows that match the query. In this case, it is literally every row of the table. This query will return an array containing:

```
Array
(
    [0] => Array
        (
            [fname] => John
            [lname] => Doe
        )

    [1] => Array
        (
            [fname] => Jane
            [lname] => Doe
        )

    [2] => Array
        (
            [fname] => Oswald
            [lname] => Trackt
        )

    [3] => Array
        (
            [fname] => John
            [lname] => Baldwin
        )

)
```

Also, notice that I did not use the "select all" symbol (`*`). While it is possible to do this with GrumpyPDO, it is not really recommended to - [even using native PDO it is not recommended for many reasons](https://stackoverflow.com/a/322216/5827005).  But again, it is possible and works the same way as using normal queries.

#### Query with variables

Now, GrumpyPDO and native PDO syntax is very very similar, that is, until you get to preparing your variables for your query. This is where GrumpyPDO is really effecient and makes using PDO way easier.

Let's say, we only want all of the rows that contain the `fname` "John".

Let's declare a variable, `$name = "John";`.

##### Organized Variables
```
$stmt = $db->run("SELECT `fname`, `lname` FROM users WHERE fname=?", [$name])->fetchAll();
```

Or, as of V1.3, the short syntax:

```
$stmt = $db->all("SELECT `fname`, `lname` FROM users WHERE fname=?", [$name]);
```

##### Named Variables
```
$stmt = $db->run("SELECT `fname`, `lname` FROM users WHERE fname=:name", ["name" => $name])->fetchAll();
```

Or, as of V1.3, the short syntax:

```
$stmt = $db->all("SELECT `fname`, `lname` FROM users WHERE fname=:name", ["name" => $name]);
```

As you can see, you pass the parameters as an array to the `run()` method, which will automatically detect that you are trying to prepare your query and will fill in the variables either in the order that they are in the query, or by the key of the array elements if you decide to do it that way.

The previous will return an array:

```
Array
(
    [0] => Array
        (
            [fname] => John
            [lname] => Doe
        )

    [1] => Array
        (
            [fname] => John
            [lname] => Baldwin
        )

)
```

### Native PDO

Assuming you have already installed setup and initialized your PDO object, we are going to call the database object `$db`.

#### Query without any variables.

```
$stmt = $db->query("SELECT `fname`, `lname` FROM users");
$result = $stmt->fetchAll();
```

This will return an array that looks like this:

```
Array
(
    [0] => Array
        (
            [fname] => John
            [lname] => Doe
        )

    [1] => Array
        (
            [fname] => Jane
            [lname] => Doe
        )

    [2] => Array
        (
            [fname] => Oswald
            [lname] => Trackt
        )

    [3] => Array
        (
            [fname] => John
            [lname] => Baldwin
        )

)
```

#### Query with variables

Let's say, we only want all of the rows that contain the `fname` "John".

```
$name = "John";

$stmt = $db->prepare("SELECT * FROM users WHERE fname=?");
$stmt->execute([$name]);
//OR
$stmt = $stmt->prepare("SELECT * FROM users WHERE fname=:name");
$stmt->bindParam(':name', $name);
$stmt->execute();

$result = $stmt->fetchAll();
```

The previous will return an array:

```
Array
(
    [0] => Array
        (
            [fname] => John
            [lname] => Doe
        )

    [1] => Array
        (
            [fname] => John
            [lname] => Baldwin
        )

)
```

Each would return the same, but _in my opinion_, the GrumpyPDO syntax is much simpler, you don't have to remember to `prepare()` (As it's always `run()`), AND it only takes 1 line for the actual query instead of 3-4. I think you could technically write native PDO all in one line, but it would be a pretty long line and would probably hurt readability. 

***

## data usage

Using `fetchAll()` will always return a PHP array, unless there was an error somewhere, so using this data is as simple as running it through a foreach loop, a for loop, or just accessing the array directly.
