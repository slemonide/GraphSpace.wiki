# Project Structure

## Modules structure:
* Space <- creates space
* Creature <- something that can live inside the graph space
* World <- a graph space filled with creatures
* Time <- allows the world to update in discrete ticks

* Graphics <- an interface that allows to render a creature on the screen

## Detailed module structure:
### Space:

* Node - a node in a graph network
* Path - a path in a network
* Plane - a regular plane
* Point - a point
* Direction - possible directions
* PointGenerator - a collection of point sets generators

![Project Structure](https://raw.githubusercontent.com/slemonide/GraphSpace/master/doc/Structure.png)
