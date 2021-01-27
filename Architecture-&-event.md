# v1

## Architecture Diagram
![architecture](https://user-images.githubusercontent.com/2178435/61933923-05f57780-afc2-11e9-8912-d25cad522724.png)
![event-flow](https://user-images.githubusercontent.com/2178435/61853456-e9d8d400-aef6-11e9-9ccc-41b1d23e270a.jpg)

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