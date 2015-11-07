#### hiweb()->request($keyMix, $def = null);
Returns the value of $ _REQUEST array
```php
echo hiweb()->request('foo'); //Return $_REQUEST['foo'] or $_GET['foo'] or $_POST['foo']
echo hiweb()->request(array('foo','bar'); //Return $_REQUEST['foo']['bar]...
echo hiweb()->request('foo2', 'noexists'); //Return 'notexist' if $_REQUEST['foo2'] is not exists
```


***


#### hiweb()->getVal_fromArr($haystack = array(), $keyMix = '', $def = null)
Returns the value of the array, including embedded keys
```php
$a = array('foo' => 'bar');
$b = array('foo' => array('bar' => 'bingo!'));
echo hiweb()->getVal_fromArr($a, 'foo'); //bar
echo hiweb()->getVal_fromArr($b, array('foo','bar')); //bingo!
```