# Tables of contents
- [Installation for laravel](#install-with-Laravel)
- [Installation for composer](#install-with-composer)

***

## Install with Laravel
Get PHP terminal style tool by running the Composer command in the command line. 
```{r, engine='bash', count_lines}
 $ composer require bvanhoekelen/terminal-style
```

Open your file and use `terminal_style()`
```php
// Print red text 
echo terminal_style('Here your text', 'red');

```

## Install with composer
Get PHP terminal style tool by running the Composer command in the command line. 
```{r, engine='bash', count_lines}
 $ composer require bvanhoekelen/terminal-style
```

Open your file and use `terminal_style()`
```php
// Require vender autoload
require_once('../vendor/autoload.php');

// Print red text 
echo terminal_style('Here your text', 'red');

```