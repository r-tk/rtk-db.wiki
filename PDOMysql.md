# PDOMysql

## Define connection
```php
use RTK\DB\DB;

DB::addInstance('default', array(
	'type'      => 'PDOMysql',
	'host'      => 'localhost',
	'user'      => 'root',
	'password'  => '',
	'database'  => 'test',
));
// or as dsn
DB::addInstance('default', array(
	'type'      => 'PDOMysql',
	'dsn'      => 'mysql:dbname=test;host=localhost',
	'user'      => 'root',
	'password'  => '',
));
```

## Get connection instance
```php
use RTK\DB\DB;

$db = DB::get('default');
```

## Query

```php
$db->exec('DO 1');
```
```php
$db->query('DO 1');
```
  * [exec](http://php.net/pdo.exec) return value is **affected rows** ( you should use exec only for queries without a return value )
  * [query](http://php.net/pdo.query) return value is **PDOStatement** object

### bind params

```php
$q = $db->prepare("SELECT * FROM table WHERE foo=? AND bar=?");
$q->execute(array($foo, $bar));
$q->fetchAll(PDO::FETCH_ASSOC);
```
  * [execute](http://php.net/pdostatement.execute) return value is **boolean**

### bind params - set datatype
```php
$q = $db->prepare("SELECT * FROM table WHERE foo=? AND bar=?");
$q->bindValue(1, $foo, PDO::PARAM_INT);
$q->bindValue(2, $bar, PDO::PARAM_STR);
$q->execute();
$q->fetchAll(PDO::FETCH_ASSOC);
```
  * http://php.net/pdostatement.bindparam
  * see http://php.net/pdo.constants for PDO::PARAM_* constants

### bind params - named placeholders
```php
$q = $db->prepare("SELECT * FROM table WHERE foo=:foo AND bar=:bar");
$q->bindValue(':foo', $foo, PDO::PARAM_INT);
$q->bindValue(':bar', $bar, PDO::PARAM_STR);
$q->execute();
$q->fetchAll(PDO::FETCH_ASSOC);
```
```php
$q = $db->prepare("SELECT * FROM table WHERE foo=:foo AND bar=:bar");
$q->execute(array(
	':foo' => $foo,
	':bar' => $bar,
));
$q->fetchAll(PDO::FETCH_ASSOC);
```

### Last Insert Id
```php
$res = $db->exec("INSERT INTO mytable set myvalue = 1;");
echo $db->lastInsertId();
```

## Select 
  * [fetch styles](http://php.net/manual/en/pdostatement.fetch.php#refsect1-pdostatement.fetch-parameters)

```php
// not recommended, no neat way to bind params or set result mode
foreach ($db->query('show tables') as $row) {
	print_r($row);
}
```

```php
$res = $db->query('show tables');
 
while ($row = $res->fetch(PDO::FETCH_ASSOC)) {
	print_r($row);
}
```

```php
$res = $db->query('show tables');
$rows = $res->fetchAll(PDO::FETCH_ASSOC);
```

### rows count / affected rows

```php
$q = $db->query('show tables');
echo $q->rowCount();
```

```php
$q = $db->prepare("UPDATE INTO mytable set myvalue=?");
$q->execute($myvalue);
echo $q->rowCount();
```
