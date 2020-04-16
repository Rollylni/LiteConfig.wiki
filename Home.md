Welcome to the LiteConfig wiki!

# set the value
```php
$file = "config.json";
$cfg = new LCF\Config($file);
$cfg->setNested("arr.key", "Hello");
$cfg->set("key", "Hi");
$cfg->save();
```

# getting value from config
```php
$cfg = new LCF\Config($file);
echo $cfg->getNested("arr.key"); //Hello
echo $cfg->get("key"); //Hi
```
# key check
```php
$cfg = new LCF\Config($file);
var_dump($cfg->exists("value")); //false
var_dump($cfg->exists("key")); //true
```
# remove key
```php
$cfg = new LCF\Config($file);
$cfg->remove("key");
echo $cfg->get("key"); //0
```
# getting all 
```php
$cfg = new LCF\Config($file);
foreach($cfg->getAll() as $key => $value) {
    echo "key: $key, value: $value";
}
```