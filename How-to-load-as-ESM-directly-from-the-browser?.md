The ESM distribution's dependencies imports are pointed as "module-name".<br>
billboard.js provides [ESM distribution file](https://unpkg.com/browse/billboard.js/dist-esm/) (can be found at `dist-esm` folder) and all the necessary dependencies imports are defined at the top as:

```js
import { timeParse, utcParse, timeFormat, utcFormat } from 'd3-time-format';
import { pointer, select, namespaces, selectAll } from 'd3-selection';
...
```

So, to execute it needs load those imports first. To be imported directly to the browser (w/o transpilation), the "module-name" location should be relative or some origin where browser could identify.

In this case, [import maps](https://caniuse.com/import-maps) can be used.

```html
<!-- specify importmaps to mapping dependencies modules and its location --->
<script type="importmap"> 
    {
      "imports": {
        "d3-time-format": "https://cdn.skypack.dev/d3-time-format",
        "d3-selection": "https://cdn.skypack.dev/d3-selection",
        "d3-brush": "https://cdn.skypack.dev/d3-brush",
        "d3-dsv": "https://cdn.skypack.dev/d3-dsv",
        "d3-drag": "https://cdn.skypack.dev/d3-drag",
        "d3-scale": "https://cdn.skypack.dev/d3-scale",
        "d3-transition": "https://cdn.skypack.dev/d3-transition",
        "d3-axis": "https://cdn.skypack.dev/d3-axis",
        "d3-ease": "https://cdn.skypack.dev/d3-ease",
        "d3-hierarchy": "https://cdn.skypack.dev/d3-hierarchy",
        "d3-interpolate": "https://cdn.skypack.dev/d3-interpolate",
        "d3-shape": "https://cdn.skypack.dev/d3-shape",
        "d3-zoom": "https://cdn.skypack.dev/d3-zoom"
      }
    }
</script>
<script type="module">
import bb, {area, line} from "https://unpkg.com/billboard.js/dist-esm/billboard.js";

bb.generate( ... );
</script>

````

Working online demo: 
- https://codepen.io/netil/pen/NWXvJrW