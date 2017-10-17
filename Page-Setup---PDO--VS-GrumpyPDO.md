# Background

One of the biggest differences between native `PDO` and GrumpyPDO is simplicity on page setup. On this wiki, I'm going to break down those differences.


***


## GrumpyPDO

### Initial Setup

Initial setup of GrumpyPDO is extremely easy. In fact, if you just want to use the default preset of GrumpyPDO, it is only one line of code! All you have to do is include the `grumpypdo.php` file.

```
include "grumpypdo.php";
```

### Connecting to your database

Actually connecting to your database is also very simple.

```
$db = new GrumpyPDO("localhost", "username", "password", "database");
```

### Presets

GrumpyPDO has what we believe to be the best `PDO` attributes altered by default.

- PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
- PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
- PDO::ATTR_EMULATE_PREPARES => false,
- charset: utf8

#### Altering presets

You can set attributes and your charset on the fly with GrumpyPDO when creating your database connection.

```
include "grumpypdo.php";

$opt = [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
];

$charset = "utf8";

$db = new GrumpyPDO("localhost", "username", "password", "database", $opt, $charset);
```

**_Note: This will completely overwrite the GrumpyPDO defaults, so you must include any attributes you want, even if they are enabled by default by GrumpyPDO!_**

**_Note: In the example above with the $opt variable, these are the default settings of the class, but I was trying to show that you can set whatever you want there._**

>But Grumpy, what if I want to use GrumpyPDO's default attributes but change my charset? 

You are able to do that as well! All you have to do is pass an empty array for the 5th parameter!

```
$db = new GrumpyPDO("localhost", "username", "password", "database", [], $charset);
```

>Oh, so I can't choose to not use any attributes?? 

Pfft, of course you can! All you have to do is pass NULL to the 5th parameter! This will cause PDO to connect without any of the parameters, in other words, it will base it off of your PHP installation defaults.

```
$db = new GrumpyPDO("localhost", "username", "password", "database", NULL, $charset);
```


***


## Native PDO

### Initial Setup

For full transparency with the class, I also want to show how you would do the exact same thing with Native `PDO`. First, you will need to set up all of your variables and generate your DSN to actually connect to your database.

```
$host = 'localhost';
$db   = '';
$user = '';
$pass = '';
$charset = 'utf8';

$dsn = "mysql:host={$host};dbname={$db};charset={$charset}";
```

### Connecting to your database

Actually connecting to your database is also very simple.

```
$db = new PDO($dsn, $user, $pass);
```

### Presets

While GrumpyPDO has a default preset of attributes, native `PDO` really doesn't. It will be based on whatever your defaults are in your PHP configs.

#### Altering presets

You can of course still add or change attributes to your connection before creating it. 

```
$host = 'localhost';
$db   = '';
$user = '';
$pass = '';
$charset = 'utf8';

$opt = [
	PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
	PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
	PDO::ATTR_EMULATE_PREPARES   => false,
];
$dsn = "mysql:host={$host};dbname={$db};charset={$charset}";

$db = new PDO($dsn, $user, $pass, $opt);
```