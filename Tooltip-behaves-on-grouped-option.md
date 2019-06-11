Explanation of how behaves the current [`tooltip.grouped`](https://naver.github.io/billboard.js/release/latest/doc/Options.html#.tooltip) option.

```js
var chart = bb.generate({
  data: {
    columns: [
	["data1", 300, 150, 300],
	["data2", 130, 150, 140]
    ],
    types: {
      data2: "scatter"
    },
  },
  tooltip: {
    grouped: true | false
  }
});
```

### true
- `bubble/scatter` chart types: display as not grouped.
- `other` chart types: display as grouped.

  ![tooltip-grouped-true](https://user-images.githubusercontent.com/2178435/58686767-a9f3e580-83ba-11e9-9bc7-ff8ee252a087.gif)

### false
- `all` chart types: display as not grouped.
  - But for the points where `line & bubble/scatter` stacks each other, there's no way on displaying all stacked data points.

    ![tooltip-grouped-false](https://user-images.githubusercontent.com/2178435/58686829-e32c5580-83ba-11e9-8f78-b262bbc0c445.gif)

  - Only shows the first-ish data from the node structure.
    > Note the below example, 'data1' set as 'scatter' type and only displays 'data1' tooltip only which is 
the first node structurally.

    ![tooltip-grouped-false-2](https://user-images.githubusercontent.com/2178435/58687191-ebd15b80-83bb-11e9-84f3-9a67ba3350d3.gif)

