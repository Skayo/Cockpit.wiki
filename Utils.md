## About
This instrument contains various utility functions that could come in handy in your project.
The utility class is already initiated by cockpit, so no need to call anything before you can use the functions.

## Functions

### `console`
An alternative to `var_dump()` that dumps messages and variables to the browser's console by outputting some JavaScript code.

#### Usage
You can use any of the inbuilt console functions (log, error, table, dir, warn, count, ...)
```
Flight::console()->log('Hello World!');
Flight::console()->error('This is an error!!!');
Flight::console()->table([['name' => 'Tom'], ['name' => 'Bob'], ['name' => 'John']]);
```