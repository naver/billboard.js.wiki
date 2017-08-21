These are rough future plans of new features and updates.

> If anyone has some opinions to tell us, please feel free to do that opening an issue :)<br>
> We're always welcoming that!

## New options

Add new options to bring more functionalities.

The planned new options are:
- Initialization callbacks:
  - onbeforeinit ([#55](https://github.com/naver/billboard.js/issues/55))
  - onafterinit ([#55](https://github.com/naver/billboard.js/issues/55))
- Data value callbacks:
  - data.onmin / data.onmax ([#8](https://github.com/naver/billboard.js/issues/8))
- To handle clippath on chart area
  - axis.clippath ([#56](https://github.com/naver/billboard.js/issues/56))
- To handle the position of the data label text
  - data.labels.position ([#21](https://github.com/naver/billboard.js/issues/21))
- Make custom legend easy to implement
  - legend.template ([#58](https://github.com/naver/billboard.js/issues/58))

## New chart types
- Radar ([#59](https://github.com/naver/billboard.js/issues/59))
- Zoomable Treemap ([#123](https://github.com/naver/billboard.js/issues/123))
- Candlestick ([#76](https://github.com/naver/billboard.js/issues/76))
- Bubble
- Polar
- more? ...

## Web based chart generator

Create a web based generator with options changing.<br>
Using this tool will facilitate to create a chart to make easy to test and see the result on the fly.


## Support of extension/plugin system

Implement interface easily adopting 3rd party extension/plugin.

## Optimization
- Make axis generation code lighter
- Make lighter SVG nodes, generating only the necessaries  ([#36](https://github.com/naver/billboard.js/issues/36))