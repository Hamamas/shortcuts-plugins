# Shortcuts plugins

`plugins.json` is the list the Shortcuts app shows under **Plugins → From GitHub**. Each plugin lives in its own public GitHub repository. To add yours, send a pull request that adds an entry:

```json
{ "name": "My Plugin", "link": "https://github.com/you/my-plugin", "about": "What it does, in one line", "icon": "code", "color": 7 }
```

Anyone can also install any public plugin by pasting its link in **Plugins → Download from GitHub**.

## Making a plugin

A plugin is a repository with a script that Node.js runs on the phone. At its top:

| File | |
|---|---|
| `plugin.json` | What it is: see below |
| `index.js` | The script (or the file `main` names) |
| `page.html` | Optional: its own page, for setup and settings |
| `package.json` | Optional: npm packages under `dependencies` are installed before it runs |

### plugin.json

```json
{
  "name": "My Plugin",
  "about": "What it does",
  "icon": "code", "color": 7,
  "main": "index.js",
  "page": "page.html",
  "packages": "cheerio@1.2.0",
  "actions": { "Orders": { "Get Price": { "in": { "Product": "Text" }, "out": { "Price": "Number" }, "note": "What to know" } } },
  "triggers": { "New Order": { "Product": "Text", "Price": "Number" } },
  "groups": []
}
```

Everything is optional. The `name` is the plugin's name in the app. A newer version is downloaded over the old one with **Update from GitHub**, and what it saved in `app.folder` is kept. Types are `Text`, `Number`, `Yes or No`, `List`, `File`, `Files`, or a choice like `"Voice|Video"`. `groups` lists the triggers that can also come from group chats.

### The script

```js
app.action('Get Price', async (input, vars) => ({ Price: 25 }))  // a shortcut runs it; input is { Product: … }
app.trigger('New Order', { Product: 'Tea', Price: 25 })          // starts automations
app.onMessage(async text => 'answer')                            // Message a Plugin, and the page's shortcuts.ask
app.status('Connected')                                          // shown in the app
app.set('Last Order', 'Tea')                                     // a variable for every shortcut
await app.run('Vibrate')                                         // runs one of the app's actions
app.folder                                                       // its own folder, kept; settings.json is in it
```

### The page

`page.html` opens with **Open Its Page**. It is served from the plugin's own files, so it can load its own `.css`, `.js` and pictures. Add `<script src="/shortcuts.js"></script>` for `window.shortcuts`:

| | |
|---|---|
| `await shortcuts.ask(message)` | Sends a text or an object to `app.onMessage`, turning the plugin on first, and gives its answer |
| `shortcuts.settings()` / `shortcuts.saveSettings(obj)` | Its `settings.json`, which the script reads in `app.folder`. When the page closes, a plugin that is on starts again with the new settings |
| `shortcuts.read(path)` | The text of a file in `app.folder`, or `""` |
| `shortcuts.status()` / `shortcuts.isOn()` / `shortcuts.turnOn(on)` | |
| `shortcuts.qr(text)` | A QR code as a picture address, for `<img src>` |
| `shortcuts.phone(text)` | A phone number with its country code, or `""` |
| `shortcuts.copy(text)`, `shortcuts.toast(text)`, `shortcuts.openApp('com.whatsapp')` | |

`alert` and `confirm` don't show. Links to other sites open outside the app.

A plugin can read everything in the app, also keys and messages: people should read a plugin before they install it.
