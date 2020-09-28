# Advanced Class Diagram for Capella

## Functionalities
Let's consider this data model:

![](https://github.com/labs4capella/advanced-class-diagram/blob/master/docs/DiagramFull.JPG)

If we remove some elements from the diagram, we will be missing a lot of information on the remaining classes:

![](https://github.com/labs4capella/advanced-class-diagram/blob/master/docs/DiagramPartial.JPG)

The purpose of Advanced Class Diagram for Capella is to compute the missing information in order to display meaningfull information on the remaining elements:

![](https://github.com/labs4capella/advanced-class-diagram/blob/master/docs/AdvancedClassDiagram.JPG)

(in this example no modification has been performed in the Capella model)

## Releases
Advanced Class diagram is normaly not dependant from Capella version
* First release (tested with Capella 1.4.1): [v1.0 20200928](https://github.com/labs4capella/advanced-class-diagram/files/5291367/advanced-class-diagram_20200928.zip)

## Installation and How to use
Download the Advanced Class Diagram Release.
Unzip into the dropins folder of your Capella installation then start Capella.

First, the Viewpoint Manager has to be used in order to activate the viewpoint on the target Capella model.
Open the Viewpoint Manager using Window / Show View / Other, then search for Viewpoint Manager.
Then select an element in your Capella model (in a diagram or Project explorer) then right click on Advanced Class Diagram in the Viewpoint Manager, reference.

![](https://github.com/labs4capella/advanced-class-diagram/blob/master/docs/ViewpointManager.png)

Then, a new layer called Advanced Class Diagram can be activated on Capella Class Diagram [CDB]

![](https://github.com/labs4capella/advanced-class-diagram/blob/master/docs/LayerActivation.png)

This layer completes the class diagram with computed information (properties, operations and relation between classes)