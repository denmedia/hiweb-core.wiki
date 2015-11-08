#### hiweb()→file()→getStr_directorySeparator()
Calculates actual folder separator character. For example, the server is XAMPP for Windows in constant DIRECTORY_SEPARATOR does not contain the correct symbol, causing some of the files connected correctly.
```php
///Return: '/' or '\'
echo hiweb()->file()->getStr_directorySeparator();
```

***

#### hiweb()→file()→getStr_filePerms($path)
Returns the permissions on the file / folder

***

#### hiweb()→file()→js($jsPath = '', $afterJQuery = true, $footer = false)
Oh-oh, this is my most popular feature Quick include file JS. The fact is that every time when a new script is very hard and inconvenient to write the path to the file. This feature will automatically find the file, located near with PHP, or will look at it in a folder JS, INCLUDE, etc ...

**Use that:**

Let's say I have a functions.php file from which I am going to connect my file script.js. Both belong to the same script within a directory. The solution is simple:
```php
hiweb()->file()->js('script');
```
For example, to connect to the same script in WordPress look like this:
```php
function my_scripts_method() {
	wp_enqueue_script('newscript',plugins_url( '/js/newscript.js', __FILE__ ), array( 'scriptaculous' ));
}    
add_action( 'wp_enqueue_scripts', 'my_scripts_method' );
```
WTF??? Too much for such a small problem .... I choose `hiweb()->file()->js(...)`!

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→