Usage name: `k`

The main API is what you will be using most often. It can add data to the `kamipass.json` file with encryption, read data, add settings, add shortcuts, etc.

## variables

```js
k.tab // The current active tab
k.subtab // The current active subtab
k.file // Configuration and data file (kamipass.json)
k.pluginsFolder // Folder to store plugins
k.pluginStoreURL // URL from where to get data for plugin store
k.encryptNotes // Encrypt notes or not
k.password // The password for the user
k.notesDelay // Amount of time after which notes will be saved after change
k.sheetsDelay // Amount of time after which passwords will be saved after change
k.verification // Data to verify password against
k.filePath // Path for the configuration and data file
k.pluginsPath // Path for the plugins folder
k.basePath // Path to the directory of the executable file
k.installedPlugins // Array of all installed plugins
k.rows // Number of rows
k.cols // Number of columns
k.colCount // Column count
k.onSave // Dictionary of everything that runs when something is saved
k.onLogin  // Dictionary of everything that runs when user logs in
```

## getFromURL

Works like a GET request made using the fetch API but it makes the request from the server instead.

```js
async function makeRequest() {
	const data = await k.getFromURL(k.pluginStoreURL);
	console.log(data);
}

makeRequest();
```

## encrypt

Encrypt data with the user's password.

```js
const e = k.encrypt("Hello world!", k.password); // You can also do it without specifying the password
console.log(e);
```

## decrypt

Decrypt data with the user's password.

```js
const d = k.decrypt("someEncryptedDataHere", k.password); // You can also do it without specifying the password
console.log(d);
```

## clearSpaces

Clear all spaces from a string

```js
console.log(k.clearSpaces("A string with a lot of spaces ! ! ! !"));
```

## installPlugin

Install a plugin that is in the kamipass GitHub repository.

```js
k.installPlugin('Backup with Discord'); // You can also put "backup-with-discord" or "bACkuP wItH-DiScoRD"
```

## uninstallPlugin

Uninstall a plugin from the app. It will uninstall the plugin even if it is not in the kamipass GitHub repository.

```js
k.uninstallPlugin('Backup with Discord');
```

## erase

Erase all of the data and configurations.

```js
k.erase();
```

## add

Add data to the `kamipass.json` file with or without encryption.

```js
// With encryption
k.add("key", "value", k.password);

// Without encryption
k.add("key", "value");
```

## read

Read data from the `kamipass.json` file without decrypting it.

```js
async function readData() {
	const d = await k.read("notesDelay");
	console.log(d);
}

readData();
```

## readEncrypted

Read data from the `kamipass.json` file after decrypting it.

```js
async function readData() {
	const d = await k.readEncrypted("passwords");
	console.log(d);
}

readData();
```

## readAll

Returns all of the data in the `kamipass.json` file in raw format without any decryption or anything.

```js
async function readAllData() {
	const d = await k.readAll();
	console.log(d);
}

readAllData();
```

## changePassword

Change the password.

```js
k.changePassword('oldPassword', 'newPassword');
```

## setPassword

Set a password or change the old one.

```js
k.setPassword('newPassword');
```

## copy

Copy something to the user's clipboard.

```js
k.copy("Hello!");
```

## setTab

Change current active tab.

```js
k.setTab('generate');
```

## setSubtab

Change current active subtab.

```js
k.setSubtab('qr');
```

## checkKey

Check for keys for doing key event listeners. Used internally for `addShortcut`.

```js
...
if (k.checkKey(event, "ctrl + i")) {
	console.log("Hello!");
}
...
```

## addShortcut

Add a shortcut.

```js
k.addShortcut(
	{
		keys: 'delete', // More examples: 'spacebar', 'ctrl + r', 'ctrl + shift + g'
		title: 'Delete QR code image',
		group: 'generate', // set to misc by default
		preventDefault: false, // set to true by default
		onlyAdd: true // set to true by default (if false then it will only add that in the shortcuts tab)
	},
	() => {
		if (k.tab == 'generate' && k.subtab == 'qr') {
			document.querySelector('#qr-box').innerHTML = '<div id="img"></div>';
		}
	}
);
```

## toggleNotesEncryption

Toggle whether to encrypt notes or not.

```js
k.toggleNotesEncryption();
```

## togglePasswordsUseMono

Toggle whether to use the monospace font for passwords or not.

```js
k.togglePasswordsUseMono();
```

## setNotesDelayTime

Set after how much time notes get saved after a change occurs.

```js
k.setNotesDelayTime(1000); // In milliseconds (1000ms = 1s)
```

## setSheetsDelayTime

Set after how much time passwords get saved after a change occurs.

```js
k.setSheetsDelayTime(1000); // In milliseconds (1000ms = 1s)
```

## togglePasswordCharset

Toggle whether to use certain characters in password generation or not.

```js
k.togglePasswordCharset('upper');
k.togglePasswordCharset('lower');
k.togglePasswordCharset('symbol');
k.togglePasswordCharset('number');
```

## addSetting

Add a setting. It has a lot of options.

```js
// Number only input field
k.addSetting({
	title: 'Auto-save delay',
	group: 'passwords',
	id: 'save-sheets-time',
	inline: 'k.setSheetsDelayTime(this.value)',
	element: 'input',
	placeholder: 'In milliseconds',
	numberOnly: true,
	value: '2000'
});

// Input field
k.addSetting({
	title: 'Old password',
	group: 'change-password',
	element: 'input',
	id: 'old-password',
	placeholder: 'Old password'
});

// Note
k.addSetting({
	title: '',
	group: 'change-password',
	id: 'password-change-error',
	type: '',
	element: 'note',
	style: 'display: none; margin-top: 1rem;'
});

// Button
k.addSetting({
	title: 'Confirm change',
	group: 'change-password',
	element: 'button',
	id: 'old-password',
	buttonText: 'Confirm',
	inline: 'i.changePassword()'
});

// Toggle
k.addSetting({
	title: 'Use monospace font',
	group: 'passwords',
	id: 'passwords-use-mono',
	inline: 'k.togglePasswordsUseMono()',
	element: 'toggle'
});

// Setting that can be used without user being logged in
k.addSetting({
	title: 'Data will be gone forever',
	group: 'erase-all-data',
	element: 'button',
	type: 'danger',
	buttonText: 'Clear',
	inline: 'k.erase()',
	loginOnly: false
});

// setting without inline code
k.addSetting({
	title: 'Just a demo',
	group: 'example',
	element: 'button',
	buttonText: 'Example'
}, (event) => {
	console.log("Hello!", event);
});
```

## focusOn

Focus on an element.

```js
k.focusOn('.tab button');
```

## focusOnCell

Focus on a specific cell.

```js
k.focusOnCell(3, 5); // (col, row)
```

## generatePassword

Generate a password. Uses the options in the password subtab of generation tab.

```js
console.log(k.generatePassword());

console.log(k.generatePassword('abcdefghij')); // Custom charset
```

## generateAndPastePassword

Generate a password and paste it.

```js
k.generateAndPastePassword(); // Custom charset cannot be used
```

## generateQR

Generate a QR code. The image is in the QR subtab of the generation tab.

```js
k.generateQR();
```

## expandRow

Expand the row of the password spreadsheet by one.

```js
k.expandRow();
```

## expandCol

Expand the column of the password spreadsheet by one.

```js
k.expandCol();
```

## generateSheet

Generate the password spreadsheet.

```js
k.generateSheet(); // (NumberOfColumnsToGenerate, NumberOfRowsToGenerate) by default (30, 30)
```

## generateSheetFromData

Generate the password spreadsheet from data. It must use the specific format for kamipass.

```js
k.generateSheetFromData(`2,6
[1,4] Hello
[2,6] World!`);
```

## saveSheet and savePasswords

Save passwords. Both saveSheet and savePasswords are the same.

```js
k.saveSheet();
k.savePasswords();
```

## saveNotes

Save notes.

```js
k.saveNotes();
```

## clearAllPasswords

Clear all of the passwords.

```js
k.clearAllPasswords();
```

## makeAdvancedEditor

Turn a normal div with contenteditable set to true to one that has a lot more features.

```js
k.makeAdvancedEditor(document.querySelector('.advanced-editor'));
```