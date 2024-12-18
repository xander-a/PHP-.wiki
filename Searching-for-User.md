# As usual to not allow users to access the direct link
```php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $userSearch = $_POST["usersearch"];
} else{
    //direct to main search form
}
```

## Process of backend

### Imports the database connection to current file
```php
   require_once "../../includes/dbh.inc.php";
```
### Assign a variale for $query (SQL script)
```php
   $query = "SELECT * FROM comments WHERE username = :usersearch;";
```
### Prepare the data object, in this case $pdo and accept query as parameter
```php
   $statement = $pdo->prepare($query);
```
### Bind the value of userSearch(username) to :userSearch placeholder
```php
   $statement->bindParam(":usersearch", $userSearch);
```
### Execute the data object
```php
   $statement->execute();
```
### Fetching the data as an array and store it
```php
   $results = $statement->fetchAll(PDO::FETCH_ASSOC);
```
### Free up resources using 
```php
        $pdo = null;
        $statement = null;
```
