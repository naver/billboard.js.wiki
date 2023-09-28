## A brief story

As you know, `billboard.js` is a forked project from the original popular chart library [C3.js](https://github.com/c3js/c3).<br>
In the early beginning, we used C3.js library and liked its easy interface and functionality.

## Necessities were raised

### Support of D3.js v4+
C3.js depends on [D3.js](https://github.com/d3/d3), but we quickly realized that C3.js couldn't be run on the latest version of D3.js (version 4+). And D3.js has changed a lot from its previous version v4, without providing the backward compatibility.

- [Changes in D3 4.0](https://github.com/d3/d3/blob/master/CHANGES.md)

It was clear that without the support of D3.js v4+, there will be a lot of difficulties forward.

### Doubt on continuation of the project
We also tried to contribute some new features, but soon figured out that the project was inactive for several months, and it seemed to have almost discontinued(ref. [Not being maintained?](https://github.com/c3js/c3/issues/1965)).

> But luckily enough, we found some activities going on for the next release on C3.js(ref. [Refactoring Plan](https://github.com/c3js/c3/issues/2033)).

**UPDATE:**<br>
Unfortunately, C3.js refactory plan didn't go well and project returned to uncertainty state.<br>
Once agin, discontinuity and worries arose among users and we wanted to gather the efforts to billboard.js. 

Hence, we wrote an open letter to maintainers and to the community proposing to '**unifying efforts**'.
- [Open Letter: Dear C3.js & the community from billboard.js](https://github.com/c3js/c3/issues/2831)

The attempt didn't go well, and finally C3.js maintainer left a short comment on one of the project issue, expressing the discontinuation of the C3.js project.

> We currently stop maintaining the repo. Please consider using billboard.js
> - https://github.com/c3js/c3/issues/2866#issuecomment-1129582495


## What is the goal of billboard.js?
We worked very hard to solve the issues below for the first release.

- ~~Support D3 v4~~
- ~~Remove SVGPathSeg polyfill (due to removal from [Chrome 48](https://bugs.chromium.org/p/chromium/issues/detail?id=539385))~~
- ~~Mobile-friendly environment~~
- ~~Transition to ES6~~
- ~~Update build tools using [webpack](https://webpack.js.org/)~~
- ~~Optimization of SVG node elements on generating chart~~
- ~~Documentation of the source code with [jsdoc](http://usejsdoc.org/)~~

This is just the beginning, and we know it isn't perfect.<br>
But with your attention and participation, we'll keep going further.

