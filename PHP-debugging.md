#### Tools

Name | Client | Server | Notes
--- | --- | --- | ---
[FirePHP](http://www.firephp.org/) | *Firebug*, Firefox | lib files with "require_once", Easy installation | 
[Xdebug](http://xdebug.org/) | | Difficult installation | 
[PHP_Debug](http://www.php-debug.com/www/) | | Installed via arvixe cPanel -> "PHP PEAR Packages" |
[PHPdbg](http://phpdbg.com/) |  | php 5.6 (on arvixe earliest feb 2015) | Comes with the 5.6 core
[php debugbar](http://phpdebugbar.com/) | | |
[Kint](http://raveren.github.io/kint/) | | | *[Availabe for wp as a plugin](https://wordpress.org/plugins/kint-debugger/)*
Custom output 1 | Console | console.log |
Custom output 2 | Webpage | echo |


[Article](http://codecall.net/2014/02/21/best-php-debugging-tools/)


#### Built-in functions

Name | Output | Notes
--- | --- | ---
var_dump | | Preferred over printr
var_export | |
[debug_backtrace](http://php.net/manual/en/function.debug-backtrace.php) | |
[debug_print_backtrace](http://php.net/manual/en/function.debug-print-backtrace.php) | |

```
echo '<pre>'; var_dump($var); die;
```