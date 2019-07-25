## Architecture

![event-flow](https://user-images.githubusercontent.com/2178435/61852956-a893f480-aef5-11e9-9c62-3f6a45bd1c7c.jpg)

## Option callbacks
At the initialization, the event callbacks flows as:
> onbeforeinit &rarr; oninit &rarr; onrendered &rarr; onafterinit

## Event callbacks

- onover/onout
  > Triggered when corresponding event happens
  
  | Callbacks | Desktop | Mobile |
  | --- | --- | --- |
  | onover | mouseenter | touchstart |
  | onout| mouseleave | touchend |

- onresize/onresized
  > Triggered when `resize` event happens.<br>
  > Flows as **onrisze &rarr; onresized**

## When `onrendered` is triggered?

`onrendered` is triggered at every moment of redraw happens.