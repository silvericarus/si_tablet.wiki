# App Creation Guide

### 🚀 Quick Start

1. Create a folder for your app: `apps/myapp/`.
2. Add these three files:

* `apps/myapp/manifest.json`
* `apps/myapp/ui.js`
* `apps/myapp/style.css` (optional)

3. Register your app in `apps/index.json` (array of folder names):

```json
["notes", "weazel", "myapp"]
```

4. Restart the resource: `restart si_tablet`.
5. Open the tablet and navigate to your app route (e.g. `/myapp`).

### 📁 Minimal folder structure

```
resources/[si_tablet]/
├─ apps/
│ ├─ index.json # app list
│ ├─ notes/
│ │ ├─ manifest.json
│ │ ├─ ui.js
│ │ ├─ style.css
│ │ └─ icon.png|svg|webp # optional (auto-detected)
│ └─ myapp/
│   ├─ manifest.json
│   ├─ ui.js
│   ├─ style.css
│   └─ icon.svg
└─ web/
  ├─ index.html
  ├─ app.js (NUI core)
  └─ style.css (core)
```

Your resource's `fxmanifest.lua` should include:

```lua
files {
    'web/*',
    'web/**/*',
    'apps/index.json',
    'apps/**/manifest.json',
    'apps/**/ui.js',
    'apps/**/style.css',
    'apps/**/icon.*'
}
```

### 🧩 `manifest.json` — Schema & example

Simple example:

```json
{
    "name": "myapp",
    "title": "My App",
    "version": "1.0.0",
    "icon": "icon.svg",
    "ui": "ui.js",
    "style": "style.css",
    "routes": [
        { "path": "/myapp", "label": "My App" }
    ],
    "scopes": []
}
```

**Supported fields**

* `name` *(string, required)*: app identifier (== folder name). **Must match** the name you use when registering in `ui.js`.
* `title` *(string, recommended)*: display title for tiles/topbar.
* `version` *(string, optional)*: semver for policies/QA.
* `icon` *(string, optional)*: relative path inside the app folder (e.g. `icon.svg`). If omitted, the core tries `icon.png|jpg|jpeg|webp|svg` automatically.
* `ui` *(string, recommended)*: app entry script (e.g. `ui.js`). If missing, the route falls back to the core router (404 or dev placeholder if enabled).
* `style` *(string, optional)*: app CSS (injected into the Shadow DOM). If omitted, you can inline styles from `ui.js`.
* `routes` *(array, recommended)*: list of routes that open your app. Can be `"/myapp"` or `{ "path": "/myapp", "label": "My App" }`.
* `scopes` *(array, optional)*: required permissions (e.g. `job:weazel`, `ace:tablet.admin`). The core hides/blocks routes if not satisfied.

**Loader validation**

* `ui` → must exist as a `.js` file in your app folder.
* `style` → must exist as `.css` if declared.
* `icon` → accepts `nui://...` or a present file.
* `routes` → normalized to objects `{ path, label }` with leading `/`.

### 🧠 Execution model (how the core mounts your app)

* When navigating to a route, the core checks whether it belongs to any app in `APP_REGISTRY` (from `manifest.json`).
* If the route belongs to your app and your `manifest.ui` exists:

1. Loads your script with `<script src="nui://<resource>/apps/<name>/<ui>.js">`.
2. Waits for you to call `window.__si_register_app('<name>', module)`.
3. Creates a **Shadow DOM** to isolate styles.
4. Injects your `style.css` inside the Shadow DOM.
5. Calls `module.mount(root, sdk)` **or** `module.render({ root, sdk })`.
6. If your `mount` returns a function, it is used as **cleanup** on route change/close.

> If the CEF engine lacks Shadow DOM support, the core **falls back** to plain DOM and injects your CSS via a `<style>` tag.

### ✍️ `ui.js` template

<pre class="language-javascript"><code class="lang-javascript">// apps/myapp/ui.js
(function(){
    function mount(root, sdk){
    // Build your UI inside `root`
        root.innerHTML = `
            &#x3C;div class="myapp-wrap">
                &#x3C;div class="toolbar">
<strong>                    &#x3C;h2>My App&#x3C;/h2>
</strong>                    &#x3C;button id="close">Close&#x3C;/button>
                &#x3C;/div>
                &#x3C;div class="content">Hello from My App&#x3C;/div>
            &#x3C;/div>
        `;


        const onClose = () => sdk?.close &#x26;&#x26; sdk.close();
        root.querySelector('#close').addEventListener('click', onClose);


        // Return cleanup to remove listeners/intervals, etc.
        return () => {
            root.querySelector('#close')?.removeEventListener('click', onClose);
        };
    }


    // Alternative render()-based API:
    // function render({ root, sdk }) { return '&#x3C;div>...&#x3C;/div>'; }


    // Important! The name must match manifest.name
    window.__si_register_app('myapp', { mount });
})();
</code></pre>

### Basic `style.css`

```css
/* apps/myapp/style.css (injected into Shadow DOM) */
:host, .myapp-wrap { box-sizing: border-box; }
.myapp-wrap { padding: 12px; color: #fff; font-family: system-ui, sans-serif; }
.toolbar { display:flex; align-items:center; justify-content:space-between; margin-bottom:8px; }
button { background:#1a1a1a; color:#eee; border:1px solid #2a2a2a; border-radius:10px; padding:8px 12px; cursor:pointer; }
button:hover { filter: brightness(1.08); }
```

### 🧰 Tablet SDK (reference)

> The SDK is provided as the second argument to `mount(root, sdk)` or inside `{ root, sdk }` in `render()`.

#### `sdk.navigate(path: string): Promise`

Navigate to another tablet route.

```javascript
sdk.navigate('/home');
```

#### `sdk.close(): Promise<void>`

Close the tablet (same as `Esc`).

```javascript
sdk.close();
```

#### `sdk.bus` — Simple event bus (inside NUI)

* `sdk.bus.on(event, handler)`
* `sdk.bus.off(event, handler)`
* `sdk.bus.emit(event, data)`

Example:

```javascript
const onNotify = (data)=> console.log('notify:', data);
sdk.bus.on('notify', onNotify);
// ...
sdk.bus.emit('notify', { text: 'Hello!' });
// cleanup
sdk.bus.off('notify', onNotify);
```

> Coming soon (if the module is enabled): `sdk.intent.send({...})` for cross-app "Share to…".

### NUI callbacks (when you need to talk to the Lua client)

Use `fetch('https://<RES>/<callback>', { method:'POST', body: JSON.stringify(data) })` or a helper `nui(name, data)` if the core exposes it.

Example (send an action to the client):

<pre class="language-lua"><code class="lang-lua">-- in NUI
fetch(`https://${RES}/myapp_doThing`, { method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify({ foo: 1 }) });


-- in Lua client
RegisterNUICallback('myapp_doThing', function(data, cb)
    -- your logic
<strong>    cb({ ok = true })
</strong>end)
</code></pre>

### 🔐 Scopes & visibility

* Declare required permissions in `manifest.scopes` (e.g. `job:weazel`, `ace:tablet.admin`).
* The client **filters** apps by scopes before sending them to the NUI.
* Enforce security on the **server**: validate scopes in your NetEvents.

```lua
-- server
local function HasAll(src, req)
    local map = PlayerScopes[src] or {}
    for _, sc in ipairs(req or {}) do if not map[sc] then return false end end
    return true
end
```

### 🪲 Quick Debug & QA

* Open the NUI console (F8 → NUI DevTools) and check for:
  * `app registered: <name>` (from `__si_register_app`)
  * `loading UI: nui://.../ui.js` (script loader)
  * `findAppByRoute /route → { name, ui, style }`
* Handy commands (if the core includes them):
  * `/tablet_reload_apps` → reload manifests and resend to NUI
* Common pitfalls
  * 404 when opening your route → bad `routes` (missing leading `/`) or `render()` not async.
  * Placeholder instead of your app → a `buildDynamicRoutes()` writing placeholders (disable it).
  * `ui.js` not executed → missing `apps/**/ui.js` in `fxmanifest` or wrong `RES` in NUI.
  * No styles → `style.css` missing or wrong path.

### Questions or want a ready-to-copy template?&#x20;

Check `apps/notes/` or duplicate that folder and change `name`, `routes`, and styles.

