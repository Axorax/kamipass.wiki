Usage name: `db`

The database API is a very simple and easy to use API. You can just use normal variables in your code but using the database API saves them in the main process. This is useful if you want other plugins to be able to use your plugin's variables or something. The format for using it is like this:

```js
db['plugin name']['variable name'] = 'value for variable';
```

Examples:

`example.js`
```js
db['example']['greeting'] = "hello!";

console.log(db.example.greeting);
```