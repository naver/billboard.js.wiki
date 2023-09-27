> ⚠️ The below criteria accurately applied starting from v3.10.0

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

> ⚠️ NOTE: legend element is "excluded" from the padding calculation.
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

> 💡 [online example](https://naver.github.io/billboard.js/demo/#ChartOptions.Padding)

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

> 💡 [online example](https://naver.github.io/billboard.js/demo/#ChartOptions.FitPadding)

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
