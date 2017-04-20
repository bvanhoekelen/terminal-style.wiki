# Tables of contents
- [Change text color](#change-text-color)
- [Change background color](#change-background-color)
- [Change text style](#change-text-style)
- [Combine multiple styles](#combine-multiple-styles)
***

## Change text color
```php
// Print red text 
echo terminal_style('Here your text', 'red');
```
Use can use: `default`, `yellow`, `red`, `green`, `light-gray` [...](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-text-color-names)

See [the full color name list here](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-text-color-names)

## Change background color
```php
// Print text with background red 
echo terminal_style('Here your text', null, 'red');
```
Use can use: `default`, `yellow`, `red`, `green`, `light-gray` [...](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-background-color-names)

See [the full background color name list here](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-background-color-names)

## Change text style
```php
// Print text in bold 
echo terminal_style('Here your text', null, null,'bold');
```
Use can use: `default`, `bold `, `dim`, `italic`, `underlined`, 'blink' [...](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-text-style-names)

See [the full text style name list here](/bvanhoekelen/terminal-style/wiki/style-%C2%BB-text-style-names)

## Combine multiple styles
```php
// Print text color red, background green and text style bold 
echo terminal_style('Here your text', 'red', 'green','bold');
```