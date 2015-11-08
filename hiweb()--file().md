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

### hiweb()→file()→js($jsPath = '', $afterJQuery = true, $footer = false)
Oh-oh, this is my most popular feature Quick include file JS. The fact is that every time when a new script is very hard and inconvenient to write the path to the file. This feature will automatically find the file, located near with PHP, or will look at it in a folder JS, INCLUDE, etc ...

**Use that:**

Let's say I have a functions.php file from which I am going to connect my file script.js. Both belong to the same script within a directory. The solution is simple:
```php
hiweb()->file()->js('script');
```
For example, to connect to the same script in WordPress look like this:
```php
function my_scripts_method() {
	wp_enqueue_script('newscript',plugins_url( '/script.js', __FILE__ ), array( 'myscript' ));
}    
add_action( 'wp_enqueue_scripts', 'my_scripts_method' );
```
WTF??? Too much for such a small problem .... I choose `hiweb()->file()->js(...)`!

Everything in this function connects all the rules of WordPress, so enjoin!

**JS script will be searched for in the following locations:**

1. `/` - The current folder in which the file functions of PHP with connection JS file `hiweb()->file()->js(...)`

1. `/js`

1. `/java`

1. `/javascript`

1. `/javascripts`

1. `/include`

1. Also in the name of the folder automatically will participate function name and class, which is located inside the function, for example:
```php
class foo{
    public function bar(){
        hiweb()->file()->js('myscript');
    }
}
$foo = new foo();
$foo->bar();
```
In this example, the function will look for files in the folder `/foo`, `/bar`, `/foo-bar` and a lot more where ...

***

#### hiweb()→file()→getStr_jsUrl($jsPath = '')
Returns the URL link to a file JS, using the same search for the file in the files as a function [`hiweb()->file()->js(...)`](https://github.com/hiweb-moscow/hiweb-core/wiki/hiweb()--file()#hiwebfilejsjspath---afterjquery--true-footer--false)

***

### hiweb()→file()→css($cssPath = '')
Here is another popular feature for me. It is just like [`hiweb()->file()->js(...)`](https://github.com/hiweb-moscow/hiweb-core/wiki/hiweb()--file()#hiwebfilejsjspath---afterjquery--true-footer--false) looks for a CSS file and attaches it to all the rules WorPress.

**JS script will be searched for in the following locations:**

1. `/` - The current folder in which the file functions of PHP with connection CSS file `hiweb()->file()->css(...)`

1. `/css`

1. `/style`

1. `/styles`

1. `/template`

***

#### hiweb()→file()→getStr_cssUrl($cssPath = '')
Returns the URL link to a file CSS, using the same search for the file in the files as a function [`hiweb()->file()->css(...)`]

***

### hiweb()→file()→inc($filePath = '', $requireOnce = true)
Connecting php file using an automated search for files that are immediately adjacent to the source file, or lying next to folders, such as:

1. `/`

1. `/inc`

1. `/include`

1. Also in the name of the folder automatically will participate function name and class, which is located inside the function, for example:
```php
class foo{
    public function bar(){
        hiweb()->file()->js('myscript');
    }
}
$foo = new foo();
$foo->bar();
```
In this example, the function will look for files in the folder `/foo`, `/bar`, `/foo-bar` and a lot more where 

***

#### hiweb()→file()→do_foldersAutoCreate($dirPath)
Create a folder and also of its subfolders, for example, we have an empty folder `foo`. It is necessary to create three subfolders **a**, **b**, **c** with the following structure `foo/a/b/c`. Create:
```php
hiweb()→file()→do_foldersAutoCreate('foo/a/b/c');
```
That's all!

Retur: TRUE - if the folders have been created, otherwise FALSE

***

#### hiweb()→file()→do_unlinkDir($dirPath)
It removes the folder with all its files and folders. The fact is that in some cases the standard methods to delete a file folder and other folders fail. This function "cleans" the contents of the folder before removing it.

***

#### hiweb()→file()→asset($slug = '', $jsMix = array(), $cssMix = array(), $excludeAdminPage = true, $excludeLoginPage = true, $loadInFooter = false)
The main function, which is crucial in the assets list. It connects required to develop a template or other plug-in scripts. _Description in the development of ..._

***

#### hiweb()→file()→

***

#### hiweb()→file()→

***

#### hiweb()→file()→