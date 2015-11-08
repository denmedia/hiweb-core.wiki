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

### hiweb()→file()→asset($slug = '', $jsMix = array(), $cssMix = array(), $excludeAdminPage = true, $excludeLoginPage = true, $loadInFooter = false)
The main function, which is crucial in the assets list. It connects required to develop a template or other plug-in scripts. _Description is still being written ..._

***

#### hiweb()→file()→includeDir($path, $jsMix = array(), $cssMix = array(), $excludeAdminPage = true, $excludeLoginPage = true, $loadInFooter = false)
Scans folder for the presence of JS files and CSS and connects them all, or at the specified masks in the variables `$ jsMix` to JS files and` $ cssMix` for CSS files.

***

#### hiweb()→file()→do_unlinkFiles($filesArr)
Removes an array of files

***

#### hiweb()→file()→do_varExportToFile($fileName, $var = null, $jsonBeauty = true)
Export variable file in JSON format

***

#### hiweb()→file()→do_copyDir($src,$dst)
Copy the entire folder along with attached files and folders

***

#### hiweb()→file()→getMix_fromJSONFile($fileName, $returnDef = null)
Returns a variable from a file with JSON data

***

#### hiweb()→file()→getStr_normalizeDirSeparates($path, $removeLastSeparators = false)
Returns the path with the correct delimiters. For example, the server is XAMPP for Windows in constant DIRECTORY_SEPARATOR does not contain the correct symbol, causing some of the files connected correctly.

***

#### hiweb()→file()→getStr_realPath($fileOrDirPath)
Convert relative path to the root folder of the real

***

#### hiweb()→file()→getStr_linkPath($fileOrDirPath)
Conversion of the real path to a relative

***

#### hiweb()→file()→getStr_urlFromRealPath($realPath)
Returns the URL to the file, based on the real path to the file

***

#### hiweb()→file()→getArr_directoryInfo($path = '')
Get the size of all attached files and folders

***

#### hiweb()→file()→getArr_directory($path, $returnDirs = true, $returnFiles = true, $getSubDirs = true)
Returns the contents of a folder in the array

***

#### hiweb()→file()→getArr_fileData($filePath, $fullInfo = false)
Returns the contents of a folder in the array

***

#### hiweb()→file()→getStr_sizeFormat($size)
Returns a formatted view of the file size of the bytes

***

#### hiweb()→file()→do_packDir($pathInput, $pathOut = '', $arhiveName = 'arhive.zip', $baseDirInArhive = true, $appendToArchive = false)
Performs a backup folder in the ZIP archive

***

#### hiweb()→file()→do_unpackToDir($archivePath, $destinationDir = '')
Unpacks ZIP archive

***

#### hiweb()→file()→getHtml_fromTpl($params = array(), $filePathOrName = null, $consoleSearchPaths = false)
Get HTML from a file using a template engine SMARTY.

This function looks for a file tpl either in the path specified `$ filePath vOrName`, or next to the original files in the current folder.

***

#### hiweb()→file()→getHtml_fromTplStr($tplStr = '', $params = array())
Get HTML from TPL line using the template

***

#### hiweb()→file()→getStr_pathBySearch($arrFileParts = '', $files = true, $dirs = false, $returnArr = false)
Returns the current path to the file from a file. `array(array('var1', 'var2', 'var3'), array('var4', 'var5', 'var6'));`

This feature is ideal for finding files on the set in the components of the array.

**Method of Use:**

If we have a file in the `foo / 3 / bar.js`, but we do not know the name of the subfolder, except that it can be named 1, 2, 3 or 4, it is necessary to use a function like this:
```php
echo hiweb()->file()->getStr_pathBySearch(array(
    'foo/',
    array(1,2,3,4),
    '/bar.js'
));
//Return: 'foo/3/bar.js'
```
In this case, the function generated by the following ways:
`foo/1/bar.js`,`foo/2/bar.js`, `foo/3/bar.js` and `foo/4/bar.js`, check them out and returned the first found the correct path to the file . Otherwise, if the file is not found, the function would return FALSE.


***

#### hiweb()→file()→do_dumpToFile( $dataMix, $filePath = '1.html', $append = true, $autoDeleteOldFile = 5 )
Writes data `$ dataMix` an HTML file. This is convenient for like your own log file. This function can be for some time (set parameter `$ autoDeleteOldFile`) repeatedly be appended information in the same file for further analysis. By default, all stored in a file `log.html` in the site root.


***

#### hiweb()→file()→getStr_fileExtension($path)
Returns the file extension, the essence of which is specified in the argument `$path`


***

#### hiweb()→file()→json($path = null, $mix = null, $beautyJSON = true)
Read / write to file JSON, taking into account search

If the option `$ mix` leave equal to NULL (no point), it will attempt to find the file` $ path` and reading from it dannyh format JSON. The function returns a JSON decoded variable or NULL - if at the time the error occurred reading the file.

***

#### hiweb()→file()→do_clearCacheDir()
Delete the folder WEB CACHE