# Core concepts

## • Language and tools

Plugins for kamipass use the JavaScript programming language. There are a few built-in APIs to make it easier to create plugins. You can also access the user's filesystem with the APIs. To make a plugin, all you need is the kamipass app and a text editor like VSCode.

## • How plugins work and what they can do

A plugin is run once when the app loads. The user cannot manually trigger it to run. This approach allows plugins to basically do anything. If you want the user to be able to manually trigger it by something like a button, then you need to add it yourself which is pretty easy, you can use `k.addSetting()` for it which will be explained later. You can also trigger code to run when certain events occur like when the user logs in or saves something.

# Creating a plugin

To create and test/develop a plugin, make a folder called `kamipass-plugins` in the same directory where the kamipass executable is located which should also be the same directory where the `kamipass.json` file is generated. If you don't want to create the folder then just install a plugin and the folder will be created which will also have the plugin you installed.

Next, create a file that ends with the `.js` extension like `example.js`. Now, open this file in your text editor of choice and modify it. You can reload the kamipass app and `example.js` will be a plugin that will get loaded. You need to reload the app everytime to make changes take effect.

The name of the file will be the name of your plugin. If your file name is `example.js` then your plugin name will be `example`. If file name is `backup-with-discord.js` then plugin name will be `Backup With Discord`.

You can put any JavaScript file in the `kamipass-plugins` folder and it will be loaded as a plugin in the app. You can also load external plugins in this way.

## Adding your plugin to the store

After you are done creating a plugin, if you want to add it to the store so that it can be downloaded by any kamipass user, you need to make a pull request to this GitHub repository or send me your plugin in Discord or any other place (I'll make sure to add credits in the code).

To make a pull request, first fork this repository, clone it onto your PC, open it with a text editor and then in the plugins folder in the root directory, create the plugin file with the `.js` extension and your plugin code. Remeber, the file name is the plugin's name as well.

Now, in the file `index.json` under the plugins folder, modify the array and add an array to the main array that will have your plugin description and plugin name either the one that you named your file or the one with spaces and capital letters. The format is like this:

```js
[
    "plugin name",
    "plugin description"
]
```

Make sure to commit the changes and push it and then create a PR.

# Support and help

Join my Discord server or message me to get help. You can find all of my links in this repository -> https://github.com/Axorax/socials