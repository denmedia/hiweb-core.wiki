#### hiweb()->request($keyMix, $def = null);
Returns the value of `$_REQUEST` array

`$keyMix` - Key in or array of sub-keys the array $ _REQUEST

`$def` - Specify the return value in the event key is not found

```php
//Return $_REQUEST['foo'] or $_GET['foo'] or $_POST['foo']
echo hiweb()->request('foo');
//Return $_REQUEST['foo']['bar]...
echo hiweb()->request(array('foo','bar'));
//Return 'notexist' if $_REQUEST['foo2'] is not exists
echo hiweb()->request('foo2', 'noexists');
```

***

#### hiweb()->getVal_fromArr($haystack = array(), $keyMix = '', $def = null)
Returns the value of the array, including embedded keys

`$haystack` - The array in which you want to find the value for a key

`$keyMix` - Key in or array of sub-keys the array `$haystack`

```php
$a = array('foo' => 'bar');
$b = array('foo' => array('bar' => 'bingo!'));
echo hiweb()->getVal_fromArr($a, 'foo'); //bar
echo hiweb()->getVal_fromArr($b, array('foo','bar')); //bingo!
```

***

#### hiweb()->debug($showBacktrace = false)
Includes DEBUG mode with the output of all errors, including fatal. Warning, this function needs to be called up to the known errors in PHP.

`$showBacktrace` - Show additional information along with errors

```php
hiweb()->debug();
```

***

#### hiweb()->print_r($mixed, $delph = 10, $echo = true)
Print the contents of the variable in HTML, including display styles

```php
$a = array('foo' => 'bar', array(1, 2));
hiweb()->print_r($a); //print array $a
```

***

#### hiweb()->do_redirect($url = '', $permanent = true)
Prints JavaScript, forcing the browser to perform a redirect to a specified URL, or the root URL of the web
```php
hiweb()->do_redirect('github.com');
```

***

#### hiweb()->getArr_clientInfo()
Returns an array of information about the browser and so on ...
```php
print_r( hiweb()->getArr_clientInfo() );
/*
array(
    'ip' => '192.168.0.1',
    'browser' => 'chrome',
    'version' => '40.32.156',
    'name' => 'Google Chrome',
    'comm' => 'Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US; rv:1.7) Gecko/20040803 Firefox/0.9.3',
    'mobile' => false,
    'platform' => 'windows'
)
*/
```

***

#### hiweb()->getBool_mobileBrowser()
Returns TRUE, if the used mobile browser

***

#### hiweb()->getStr_debugBacktraceFunctionLocate($depth = 1)
Returns the path of the file and line where the routine is started
`$depth` - depth of parenthood

##### Usage in sample.php file:
```php
function foo(){ echo hiweb()->getStr_debugBacktraceFunctionLocate(1); }
foo();
//Return: var/user123/www/sample.php : 1
```

***

#### hiweb()->getStr_baseDir()
Returns the root directory of the site. This function automatically detects the root folder of the site, starting on the search folder with the file index.php
```php
echo hiweb()->getStr_baseDir();
//Return: var/user123/www/
```

***

#### hiweb()->getStr_baseUrl()
Returns the root URL of the site, including the fact if the site lay in a subfolder or domain 3 levels
```php
echo hiweb()->getStr_baseUrl();
//Return: http://mysite.net
```

***

#### hiweb()->getStr_requestUrl()
It returns the requested URL, relative to the root URL
```php
echo hiweb()->getStr_requestUrl();
//Return: /foo/bar/?foo=bar
```

***

#### hiweb()->getStr_urlFull()
Returns the full URL requested
```php
echo hiweb()->getStr_urlFull();
//Return: http://mysite.net/foo/bar/?foo=bar
```

***

#### hiweb()->do_mail($to=null, $theme='тема письма', $htmlContent='текст сообщения', $from = null)
Send mail to one or more recipients
`$to` - Address box, or 'mail1 @ mail.ru, mail2 @ mail.ru ...', or array (mail1@mail.ru, mail2@mail.ru, ...)
`$theme` - Theme of message
`$htmlContent` - html content of message
`$from` - from line, eg `DenMedia <mymail@mail.net>`

***

#### hiweb()->cache($result = null) / hiweb()->cacheExists()
Caches and returns data
```php
function foo($bar){
    //Return cache if them exists
    if(hiweb()->cacheExists()) return hiweb()->cache();
    //The long and hard in the implementation of the code
    for ($i = 1; $i <= 100000000000000000000000000; $i++) {
        $bar = $bar * 2 + $bar;
    }
    //Create cache, using our argument
    return hiweb()->cache($bar);
}
//The first execution of the entire, using our argument
echo foo(2);

//Bypassing all code of the function returns the value already cached, using our argument
echo foo(2);

//The first performance of the same function, but with a new value will automatically create another cache with another value
echo foo(3);
```