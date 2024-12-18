# The important stuff I pick here is the database conenction code.

```php
<?php 

$dsn = "mysql:host=localhost;dbname=<name_of_database>";
$dbusername = "root";
$dbpassword = "";

try {
    $pdo = new PDO($dsn, $dbusername, $dbpassword);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    echo "Connection Failed: ". $e->getMessage();
}   

```

# On the form, you always need to put the backend file into the action=" "

# On backend side, you need to add this code in order to not access the site with link or webpage link.

```php
if ($_SERVER["REQUEST_METHOD"] == "POST") 
```

# Process of backend:
## Making a variable out of the data from the form
## make sure to run the connection database file
## The SQL query (either insert, update, or delete)
## Bind the variable in a parameter for sql injection
## Execute it