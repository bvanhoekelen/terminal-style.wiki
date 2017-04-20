# Welcome to the php terminal style tool wiki!

<p align="center"><img src="/bvanhoekelen/terminal-style/raw/master/assets/banner.png" alt="PHP terminal syle tool"/></p>

## Documentation
- [Installation guide](/bvanhoekelen/terminal-style/wiki/Doc-%C2%BB-Installation-guide)
- [How to use](/bvanhoekelen/terminal-style/wiki/Doc-%C2%BB-How-to-use)
- [Function overview](/bvanhoekelen/terminal-style/wiki/Doc-%C2%BB-functions)
- Text stylen
    - [Text color names](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-text-color-names)
    - [Background color names](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-background-color-names)
    - [Text style names](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-text-style-names)
***

## Easy to use
```php
// Print red text 
echo terminal_style('Here your text', 'red');

// Print red background 
echo terminal_style('Here your text', null, 'red');

```