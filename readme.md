

# <center> Click Run </center>

![screenshort1](https://raw.githubusercontent.com/blanhhy/acode-plugin-click-run/refs/heads/main/docs/images/screenshort1.jpg)

<center> Individual run button for each plugin. </center>

---

Acode lacks a unified API for the [**▶**] button, which results in every plugin that includes execution logic adding its own button to the header. 

If several such plugins are installed, the header becomes cluttered with nearly identical [**▶**] buttons—making them difficult to distinguish—while also severely encroaching on the limited screen space at the top of the mobile interface.

Click Run fixes that:  

Click Run provides a menu containing various runners, which is then rendered as a single, unified button.

# Click-run APIs

Below are some guidelines to help you use the Click-run API.

## Registering a runner

Click Run defines the `runButton` module. Plugin load order is not guaranteed, so wait for the plugin before requiring the module and handle the case where Click Run is not installed:

```js
const CLICK_RUN_PLUGIN_ID = "acode.plugin.clickrun";

function withRunButton(callback) {
  const runButton = acode.require("runButton");
  if (runButton) return callback(runButton);

  acode
    .waitForPlugin(CLICK_RUN_PLUGIN_ID)
    .then(() => {
      const runButton = acode.require("runButton");
      if (runButton) callback(runButton);
    })
    .catch(() => {
      // Click Run is not installed or failed to load.
    });
}
```

### Single-file runner

```js
withRunButton((runButton) => {
  const dispose = runButton.registerFileRunner({
    id: "my.plugin.mylang",
    name: "Run MyLang",
    runnable: ({ file }) => !!file && file.filename.endsWith(".mylang"),
    run: ({ file }) => runMyLang(file),
  });
});
```

### Project runner

```js
withRunButton((runButton) => {
  const dispose = runButton.registerProjectRunner({
    id: "my.plugin.project",
    name: "Run MyLang project",
    runnable: ({ folder }) => !!folder && hasProjectMarker(folder.url),
    run: ({ folder }) => runProject(folder.url),
  });
});
```

>[!Note]
> Call `dispose()` from **your plugin**'s unmount callback.

## API

`acode.require("runButton")` returns:

| Method                      | Description                                                            |
| --------------------------- | ---------------------------------------------------------------------- |
| `register(options)`         | Registers a runner. Returns a disposer that unregisters it.            |
| `registerFileRunner(opts)`  | Same as `register()` with `category: "file"`.                          |
| `registerProjectRunner(opts)` | Same as `register()` with `category: "project"`.                     |
| `unregister(idOrAction)`    | Removes a runner by id or by object.                                   |
| `getActions()`              | All registered runners, in registration order.                         |
| `getAction(id)`             | A registered runner by id.                                             |
| `getActiveActions()`        | Runners that were active during the last evaluation.                   |
| `getContext()`              | The current `RunContext`.                                              |
| `refresh()`                 | Re-evaluates every `runnable()`; resolves with the active runners.     |
| `on(event, listener)`       | Subscribes to `register`, `unregister` or `active-change`. Returns an unsubscribe function. |
| `off(event, listener)`      | Removes a listener.                                                    |

### Runner options

| Field      | Required           | Description                                                              |
| ---------- | ------------------ | ------------------------------------------------------------------------ |
| `name`     | yes                | Label shown in the menu.                                                 |
| `category` | via `register()`   | `"file"` or `"project"`.                                                 |
| `runnable` | yes                | `(context) => boolean \| Promise<boolean>`. Errors count as `false`.     |
| `run`      | yes                | `(context) => void \| Promise<void>`. Errors are logged.                 |
| `id`       | no                 | Unique id; registering an existing id replaces that runner. Auto-generated when omitted. |
| `icon`     | no                 | Material icon class shown in the menu, defaults to `play_arrow`.         |

### RunContext

```ts
{
  file: Acode.EditorFile | null; // active editor file
  folder: Acode.Folder | null;   // folder containing the file, if opened in Acode
  uri?: string;                  // file.uri
  filename?: string;             // file.filename
}
```

## Notes

- Register once and dispose on plugin unmount. 
  >Registrations live in a shared store, so runner plugins are not asked to register again when Click Run is reloaded or updated.
- `id` values must be unique across plugins (prefix them with your plugin id).
  >Registering a duplicate id replaces the previous runner.
- Keep `runnable()` cheap.
  >It runs for every registered runner on every file/folder/content change.
