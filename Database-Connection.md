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

### On the form, you always need to put the backend file into the action=" "
```php
    <form action="/formHandler.inc.php" method="post">
        <input type="text" name="username" placeholder="Username">
        <input type="password" name="password" placeholder="Password">
        <input type="text" name="email" placeholder="Email">
        <button>Sign Up</button>
```

### On backend side, you need to add this code in order to not access the site with link or webpage link.

```php
if ($_SERVER["REQUEST_METHOD"] == "POST") 
```

## Process of backend:
### Making a variable out of the data from the form or inputs from the user
### hhtmlspecialchars will translate html or javascript codes to special chars
```php
    $username = htmlspecialchars($_POST["username"]);
    $password = htmlspecialchars($_POST["password"]);
    $email = htmlspecialchars($_POST["email"]);
```
### Make sure to run the connection database file
```php
   require_once"../includes/dbh.inc.php";
```
### The SQL query (either insert, update, or delete)
```php
    $query = "INSERT INTO users(username, password, email) VALUES(:username, :password, :email);";
```
###Prepare the data object or $pdo in this case
```php
   $statement = $pdo ->prepare($query);
```
### Bind the inputs to their placeholders (:username, :password, :email) and execute
```php
        $statement -> bindParam(":username", $username);
        $statement -> bindParam(":password", $password);
        $statement -> bindParam(":email", $email);
        $statement -> execute();
```
### Free up space, this is like malloc in C
```php
        $pdo = null;
        $statement = null;
```
### Redirect to the index.php (main webpage)
```php
   header ("Location: index.php");
```
### Terminate the process
```php
   die();
```