## Plugin Interface Design

### a) Basic Usage

```js
const chart = bb.generate({
    plugins: [
        new PluginA({ options }),
        new PluginB( ... ),
        ...
    ]
});

// Accesing plugin property
// [PluginA Instance, PluginB Instance, ...]
chart.plugins;
```

- Basically, `plugin`'s option should be completely isolated with the main chart option value.
- The plugin instance will be reachable via `.plugins` property.

### b) Lifecycle & Hooks
![image](https://user-images.githubusercontent.com/2178435/56702859-2141b400-6741-11e9-8f07-bfd1eab99583.png)

- The call for every phase happens once, except the `rendering`.
- `Rendering` phase, will be triggered as of `chart.internal.redraw()` is called.
  

### c) Plugin Interface
- Every lifecycle hooks will be overridden if set.
- At the `$beforeInit`, will be set `$$` instance variable having the current `chart.internal` reference, which you can access from the plugin.

```js
class PluginA {
    constructor(options) {
        ...
    }

    // chart.internal.beforeInit()
    // - The current chart instance will be set as `$$` instance member at this hook
    $beforeInit: function(){}
    
    // chart.internal.init()
    // the 'real' ininitialization happens here
    $init: function(){}
    
    // chart.internal.afterInit()
    $afterInit: function(){}
    
    // chart.internal.redraw()
    $redraw: function(){
        // will be called every re-rendering happens
    }
    
    // chart.destroy()
    $willDestroy: function(){}
}
```

- #### Extending Plugin.js
  For all plugins are recommended(but not mandatory) to extend Plugin class (src/plugin/Plugin.js).
  > If you want your plugin to be distributed with `billboard.js` official package, you must extend `Plugin` class.
  ```js
  import Plugin from "../Plugin";

  export default class Stanford extends Plugin {
      ...
  }
  ```

- The package name for plugin can be any, but to be distinguished is recommended put `billboardjs-plugin-` as prefix.
  > billboardjs-plugin-$PLUGIN-NAME

### d) Plugin File structure

#### Directory
```sh
/src
    Plugin.js  # Plugin interface class
    ./PluginA   # Plugin directory
        index.js  # Plugin entry point
      ...
```

#### Build
```sh
/dist
    ./plugin
          billboardjs.plugin.stanford.js
          billboardjs.plugin.stanford.min.js
```