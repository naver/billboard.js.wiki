> [!WARNING]
> The below criteria accurately applied starting from v3.10.0<br>
> There're remained inconsistency and will try to make adjustments in the future release.

<details>
<summary>Inconsistency of padding on previous versions (click to expand)</summary>

## Why stayed as is?
- The inconsistency of padding application stayed from the legacy(from the start of the fork).
- Adjusting it, was extremely risky and hard, because it will affect entire chart rendering position.
  Also can break backward compatibility.

## General condition 

```js
padding: {
   top: 0,
   bottom: 0,
   left: 0,
   right: 0
},
axis: {
   x: {show: true},
   y: {show: true},
   y2: {show: true},
}
```

## v1.12

a) with legend

&nbsp; | Non rotated axis | Rotated Axis
:---: | :---:| :---:
Demo | https://jsfiddle.net/netil/0kbq419d/14/ | https://jsfiddle.net/netil/0kbq419d/22/
Screenshot | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/ab5b26cc-a9f6-4b65-8006-aa1378e338a7"> | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/ddb1e81b-4cde-4c89-8c41-26e879332f58">
Observation | - y axis vertical line remain shown<br>- y2 axis vertical line remain shown<br>- x axis remain shown completely with the legend | - y axis vertical line remain shown<br>- y2 axis vertical line remain shown<br>- x axis remain shown completely with the legend

b) without legend (`legend.show=false`)

&nbsp; | Non rotated axis | Rotated Axis
:---: | :---:| :---:
Demo | https://jsfiddle.net/netil/0kbq419d/36/ | https://jsfiddle.net/netil/0kbq419d/37/
Screenshot | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/f5e25a84-3889-4fc6-8349-951395f14702"> | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/c48801c3-6298-407b-ba97-5a2ae96f3fde">
Observation | - `padding.bottom=0`, but x axis remain shown<br>- removed the space where legend occupied | render same as `with legend` case, but legend is hidden

## v2.1.4

a) with legend

&nbsp; | Non rotated axis | Rotated Axis
:---: | :---:| :---:
Demo | https://jsfiddle.net/netil/0kbq419d/20/ | https://jsfiddle.net/netil/0kbq419d/24/
Screenshot | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/90772458-2c04-47f5-9b46-24acc6445849"> | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/489a341f-0ea7-4a23-9d8d-f4c09add6365">
Observation | - y axis is hidden completely<br>- y2 axis vertical line remain shown<br>- x axis remain shown completely with the legend | - y/y2 axes are fully shown<br>- x axis is hidden

b) without legend (`legend.show=false`)

&nbsp; | Non rotated axis | Rotated Axis
:---: | :---:| :---:
Demo | https://jsfiddle.net/netil/0kbq419d/39/ | https://jsfiddle.net/netil/0kbq419d/41
Screenshot | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/a7e7a847-b05a-4030-ab05-d9dacff66305"> | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/dd58c108-07fb-4854-9a6f-af5194d52acc">
Observation | - `padding.bottom=0`, but x axis remain shown<br>- removed the space where legend occupied | render same as `with legend` case, but legend is hidden


## v3.5

a) with legend

&nbsp; | Non rotated axis | Rotated Axis
:---: | :---:| :---:
Demo | https://jsfiddle.net/netil/0kbq419d/18/ | https://jsfiddle.net/netil/0kbq419d/26/
Screenshot | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/3bfe25e8-8a64-486f-b28a-b46c60b60d69"> | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/71106241-80bb-4499-87fa-d5ca99258263">
Observation | - y axis is hidden completely<br>- y2 axis vertical line remain shown<br>- x axis remain shown completely with the legend | - y/y2 axes are fully shown<br>- x axis is hidden

b) without legend (`legend.show=false`)

&nbsp; | Non rotated axis | Rotated Axis
:---: | :---:| :---:
Demo | https://jsfiddle.net/netil/0kbq419d/43/ | https://jsfiddle.net/netil/0kbq419d/44/
Screenshot | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/eb40ccee-82cc-4fa0-a979-46969513ecf0"> | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/de086b5d-0de3-470f-a259-a88ba2c2781e">
Observation | - `padding.bottom=0`, but x axis remain shown<br>- removed the space where legend occupied | render same as `with legend` case, but legend is hidden


## General Direction
- when padding set to 0, it should starting from shape area
  - in this case, in the condition where axes are shown, they should be hidden
- in the previous version, legend visibility remained visible even padding set to 0, because of legend height.
  - to keep this behavior, legend will be excluded from the padding calculation.
  - if need control legend visibility, it can be easily manipulated by option: `legend.show=false`.

## v3.10.3

a) with legend

&nbsp; | Non rotated axis | Rotated Axis
:---: | :---:| :---:
Demo | https://jsfiddle.net/netil/0kbq419d/50/ | https://jsfiddle.net/netil/0kbq419d/52/
Screenshot | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/930c0a68-2c81-4d42-bac4-7ec815f7a868"> | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/0b7a5153-4142-49f1-a1e0-ec482dc087d3">
Observation | - y/2 axes are hidden completely<br>- part of x axis remain shown with the legend, due to the legend's height | - x/y2 axes are hidden completely<br>- part of y axis remain shown with the legend, due to the legend's height

b) without legend (`legend.show=false`)

&nbsp; | Non rotated axis | Rotated Axis
:---: | :---:| :---:
Demo | https://jsfiddle.net/netil/0kbq419d/48/ | https://jsfiddle.net/netil/0kbq419d/49/
Screenshot | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/f8455615-8b7f-479c-9607-dcebdb0dae65"> | <img width="500" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/d970e687-08b7-49ee-872a-245a7b381fe7">
Observation | all axes are hidden completely | all axes are hidden completely

</details>

-----------

# Default padding

- Axis based chart will have default padding values(which vary based on options) as follows.
- Options which can make influential are:
  - axis displays (`axis.[x|y|y2].show`)
  - axis position (`axis.[y|y2].inner`)

<img width="688" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/085abe4b-93ec-49ee-935f-b3855f1d963f">

## Specifying padding values

- Padding value will start from the chart shape's area.
- Specifying all direction's value as 0(zero), will make axes to be hidden.
  - If want remove axes letting only chart shape visible, use `padding=false` instead.

```js
padding: {
  top: 0,
  bottom: 0,
  left: 0,
  right: 0 
}
```
<img width="688" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/36ac9e1d-cd56-4906-8ac7-7bac5eab85c0">

> [!NOTE]
> Legend element is "excluded" from the padding calculation.
> - On `padding` dimension, legend element isn't included.
> - Hence, when legend element is visible, specifying `padding.bottom=0` will not behave hiding bottom area.
>   - If want legend element to be hidden, set `legend.show=false`.
> <img width="688" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/c93c0caf-3ed9-40bd-a7b5-3d4089e6262b">

# `padding=false`

If just wants remove all other elements, rather than adjusting with padding values, use `padding=false` instead.

```js
padding: false
```

<img width="688" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/d6c2e9c2-b6a8-44ff-8b6b-133b1bf61d77">

> [!TIP]
> [online example](https://naver.github.io/billboard.js/demo/#ChartOptions.Padding)

# 'Fit' padding

- When `padding.mode='fit'` is set, will remove padding values as possible.
  - Padding will vary based on variety of different option combination.
  - "possible" means, will remove padding, but letting visible elements to not hide and occupying container element.

```js
padding: {
  mode: "fit"
}
```

<img width="688" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/e6b8c01a-cb5c-497b-b171-4512dff6c36c">

> [!TIP]
> [online example](https://naver.github.io/billboard.js/demo/#ChartOptions.FitPadding)

## Specifying padding values

- Padding value will start from the 'fit' mode state, relatively.
- Specifying all direction's value as 0(zero), will stay same as the 'fit' mode initial state.
- All padding values will be increased starting from the 'fit' mode initial state.
  - The below example shows, all padding directions are given `20px`, and paddings are set starting from visible element's position.

```js
padding: {
  mode: "fit",
  top: 20,
  bottom: 20,
  left: 20,
  right: 20 
}
```
<img width="711" alt="image" src="https://github.com/naver/billboard.js/assets/2178435/fef88d35-c079-400c-9249-cf3e8658fd14">
