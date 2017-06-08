## A brief story

As you know, `billboard.js` is the forked project from the original popular chart library [C3.js](https://github.com/c3js/c3).<br>
In the early beginning, we used C3.js library and liked the way of ease interface and functionality which was provided.

## Necessities was raised

### Support of D3.js v4+
C3.js depends on [D3.js](https://github.com/d3/d3), but quickly we realized that C3.js couldn't be run on the latest version of D3.js (version 4+) and from the v4, D3.js has changed a lot without having the backward compatibility.

- [Changes in D3 4.0](https://github.com/d3/d3/blob/master/CHANGES.md)

It's clear, without support of D3.js v4+, there will be a lot of difficulties going forward.

### Doubt on continuation of the project
Also tried to contribute some new features, but figured out that the project was inactive for several months, and it was seems to be almost discontinued(ref. [Not being maintained?](https://github.com/c3js/c3/issues/1965)).

> But, luckly on side of C3.js, new activity to continue the next release was detected(ref. [Refactoring Plan](https://github.com/c3js/c3/issues/2033)).

## What was the goal of billboard.js?
We started to solve below issues for the first release, and we worked very hard to do so!

- Support D3 v4
- Remove SVGPathSeg polyfill (due to removal from [Chrome 48](https://bugs.chromium.org/p/chromium/issues/detail?id=539385))
- Friendly on mobile environment
- Transition to ES6
- Update build tools using [webpack](https://webpack.js.org/)
- Optimize SVG node elements on generating chart
- Document source code with [jsdoc](http://usejsdoc.org/)

This is just the beginning, and we know that isn't really perfect.<br>
But, with your attention and the participation, we believe going further.