Explanation on how behaves for dynamic loading according given option & data.

## 1) When `x` value is given for data loading

### Indexed & Timeseries axis type

```js
// initial
columns: [
	["x", 0, 10, 15, 20, 25],
	["a", 12, 15, 6, 23, 13]
]
```

#### Case 1
Will replace the previous axis `x` value.

```js
// the previous `x` will be replaced
chart.load({
	columns: [
		["x",0, 5, 7, 12, 20],
		["a", 12, 9, 31, 26, 17]
	]
});
```
![load-01](https://user-images.githubusercontent.com/2178435/60854162-2f7c7800-a23a-11e9-80ac-7c99f31bad13.gif)


#### Case 2
Will add new axis ticks, coordinated with the existing `x` ticks values.

```js
// the previous `x` will not be replaced
chart.load({
	columns: [
		["x",0, 5, 7, 12, 20],
		["b", 12, 9, 31, 26, 17]
	]
});
```
![load-02](https://user-images.githubusercontent.com/2178435/60854173-360aef80-a23a-11e9-9f1d-8003258358e9.gif)


#### Case 3
If contains initial dataset(in this case 'a'), it will act as `case 1`.

```js
chart.load({
	columns: [
		["x",0, 5, 7, 12, 20],
		["a", 7, 7, 7, 7, 7],
		["b", 12, 9, 31, 26, 17]
	]
});
```
![load-03](https://user-images.githubusercontent.com/2178435/60854179-3c00d080-a23a-11e9-9ca2-fb1d4f21ca5e.gif)


### Category axis type

For `category` axis type, in all circumstances when `x` value is given on data load, it will replace the previous x tick values.

```js
// initial
data: {
	x: "x",
	columns: [
		["x", "a1", "a2", "a3", "a4", "a5"],
		["a", 12, 15, 6, 23, 13]
	]
},
axis: {
	x: {
		type: "category"
	}
}
```

#### Case 1
Will replace the previous axis `x` value.

```js
// the previous `x` will be replaced
chart.load({
	columns: [
		["x", "a3", "a4", "a5", "a6", "a7"],
		["a", 12, 9, 31, 26, 17]
	]
});
```

![load-04](https://user-images.githubusercontent.com/2178435/60854808-7a978a80-a23c-11e9-9afc-f7a58cb53b52.gif)

#### Case 2
Will replace the previous axis `x` value.

```js
// the previous `x` will be replaced
chart.load({
	columns: [
		["x", "a3", "a4", "a5", "a6", "a7"],
		["b", 12, 9, 31, 26, 17]
	]
});
```

![load-05](https://user-images.githubusercontent.com/2178435/60854816-8420f280-a23c-11e9-853b-a088eeb13c6f.gif)

#### Case 3
Will replace the previous axis `x` value.

```js
// the previous `x` will be replaced
chart.load({
	columns: [
		["x", "a3", "a4", "a5", "a6", "a7"],
		["a", 7, 7, 7, 7, 7],
		["b", 12, 9, 31, 26, 17]
	]
});
```

![load-06](https://user-images.githubusercontent.com/2178435/60855001-175a2800-a23d-11e9-9138-da9bc4b876e3.gif)


## 2) When `x` value is not given for data loading

### Indexed, Timeseries & Category axis type

Basically, the tick will degrade when given data length is smaller than the original length. Otherwise, it will maintain same length even loading data length is greater than the original.

```js
// initial
columns: [
	["x", 0, 10, 15],
	["a", 12, 15, 6]
]
```

#### Case 1
When load data length < original data length.

```js
// previous 'x' will be scaled according the given data length
chart.load({
	columns: [
		["a", 12, 9]
	]
});
```
![load-07](https://user-images.githubusercontent.com/2178435/60855762-f6df9d00-a23f-11e9-8543-ea05f35c2a3f.gif)

```js
// will add dataset 'b' to be displayed, w/o changes
chart.load({
	columns: [
		["b", 12, 9]
	]
});
```
![load-08](https://user-images.githubusercontent.com/2178435/60861233-a58dd880-a254-11e9-99cb-410d8f51ae0a.gif)


#### Case 2
When load data length > original data length.

```js
// the last 2 data will be cut off to be fit with the 'x' length
chart.load({
	columns: [
		["a", 12, 9, 31, 22, 20]
	]
});
```
![load-07-2](https://user-images.githubusercontent.com/2178435/60855766-fc3ce780-a23f-11e9-9a00-c68b532b2cf3.gif)

```js
// the last 2 data will be cut off to be fit with the 'x' length
chart.load({
	columns: [
		["b", 12, 9, 10, 20, 30]
	]
});
```
![load-08-2](https://user-images.githubusercontent.com/2178435/60861239-ade61380-a254-11e9-9092-6fcfb44905f6.gif)
