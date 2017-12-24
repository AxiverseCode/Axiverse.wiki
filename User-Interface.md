Central to this engine is a user interface and windowing system. The game which we want to build will be heavy on user interface with support for graphs and other forms of data visualization. In this engine, we use Direct2D and DirectWrite for rendering. This gives us high quality rendering and support for complex font rendering. 

## Control
Inspired on .net's Windows Form system, the user interface is represented by a control tree. Possibly we want a more granular model like the DOM or some kind of composable model like React.

## Canvas
The canvas object is similar to the svg element in html. It holds layers, transforms, and primitive information which are drawn within a clipped control. It can also be cached and modified via an interface for data similar to [d3.js](https://d3js.org/)