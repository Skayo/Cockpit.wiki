This instrument contains various utility functions that could come in handy in your project.
These functions are automatically registered and mapped to Flight, so just add 'utils' to your `Cockpit::useInstruments` and you can use them right away.

## Functions

### `console`
An alternative to `var_dump()` that dumps messages and variables to the browser's console by outputting some JavaScript code.

#### Usage
You can use any of the inbuilt console functions (log, error, table, dir, warn, count, ...)
```php
Flight::console()->log('Hello World!');
Flight::console()->error('This is an error!!!');
Flight::console()->table([['name' => 'Tom'], ['name' => 'Bob'], ['name' => 'John']]);
```