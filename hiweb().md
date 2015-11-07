### hiweb()->request($keyMix, $def = null);
Returns the value of $ _REQUEST array
```php
hiweb()->request('foo'); //Return $_REQUEST['foo'] or $_GET['foo'] or $_POST['foo']
hiweb()->request(array('foo','bar'); //Return $_REQUEST['foo']['bar]...
hiweb()->request('foo2', 'noexists'); //Return 'notexist' if $_REQUEST['foo2'] is not exists
```