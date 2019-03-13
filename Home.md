# First Fish

_Click image for video (external site)_
[![Puffer Fish](https://i.vimeocdn.com/video/760086631.jpg?mw=1800&mh=1013)](https://vimeo.com/317806201)

# Notes

![Big Mouth Billy Bass (see license in repository)](https://upload.wikimedia.org/wikipedia/commons/thumb/3/34/Big_Mouth_Billy_Bass_The_Singing_Sensation.jpg/320px-Big_Mouth_Billy_Bass_The_Singing_Sensation.jpg)

_Photo license information located in repository._

## Original Big Mouth Billy Bass version was modified as follows:

- Skeleton extracted
- Two [555-based square-wave generators](https://tinkersphere.com/ics/1788-square-wave-signal-generator-ne555-pulse-module-w-led-indicator-5-15v.html) were used to control mouth and body/tail motions
- Circuits modified by using 104 trim pot (10k ohm) to increase period
- Body and tail motions were connected, simplifying motions
- N-channel MOSFETS used to interface square-wave signal with motors
- Custom enclosure fabricated to minimize footprint
- Slide switch to control power

## Newer Big Mouth Billy Bass version modified as follows:

- Skeleton extracted
- Two [555-based square-wave generators](https://tinkersphere.com/ics/1788-square-wave-signal-generator-ne555-pulse-module-w-led-indicator-5-15v.html) were used to control mouth and body/tail motions
- Circuits modified by using 104 trim pot (10k ohm) to increase period
- 555-timer circuit used for body/tail motion control had output and its inverse sent to [motor driver board](https://tinkersphere.com/arduino-compatible-components/1992-drv8833-dcstepper-motor-driver-breakout-board.html)
- Slide switch to control power