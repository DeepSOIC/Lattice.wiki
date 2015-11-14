[[solar_plant_tutorial/goal.png]]

This tutorial covers a large number of lattice workbench tools. After going through the tutorial, you should learn, how to generate 2d arrays using 1d arrays, how to align a placement to a center of a face, how to populate arrays with shapes, how to use projection tool, and how to undo translational part of a placement.

It is assumed that you know, what a placement is, and that you are familiar with PartDesign workbench and general modeling in FreeCAD.
# 0. Initial steps
First up, let's make the tower with light absorber target on top of it. Please make the tower yourself; general modeling is not part of this tutorial.

[[solar_plant_tutorial/00_01_tower.png]]

# 1. Generating 2d array where mirrors are to be placed
## 1.1. Define area.
First, outline the area where the array needs to be made.
Make a sketch on XY plane, draw a rectangle, close the sketch. There is no need to constrain the sketch, it can be left as-drawn.
[[solar_plant_tutorial/01_01_area.png]]

## 1.2. Generate two linear arrays along the edges of area
Select the bottom edge of the area sketch, and invoke Lattice LinearArray command. You should get this:
[[solar_plant_tutorial/01_02_01_steparray.png]]

That's not what we are after. You might notice, that the edge defines the step of the array. That's because the array is in 'StepN' mode by default, which means it is driven by step distance and number of occurrences.

So, select the newly created array, and in Combo View, in Properties, on Data tab, set 'Mode' property to 'SpanN', and 'Driven Property' to 'Span'. Looks much better now:
[[solar_plant_tutorial/01_02_02_spanarray.png]]

We are not yet ready to to have orientations, so we need to get rid of any orientation in the placements, as they will only complicate matters. Note that the markers are pointing to the left, against our global X axis. This is because by default, linear array items ate oriented along array axis. This can be changed by modifying 'Orient Mode' property. Set it to None, so that we don't have any rotation components in the placements. After changing that, the markers should be oriented along global X axis, and the result will look like this:
[[solar_plant_tutorial/01_02_03_noneorient.png]]

Now, repeat the above steps for another edge of the Area sketch. Modify the number of occurrences to 6 ('Number Linear' property). The result should look like this:
[[solar_plant_tutorial/01_02_04_secondarray.png]]

### Let's have some fun! 
Open the area sketch for editing and drag stuff around. The arrays should adapt to changes to sketch, because parametric links to edges were established at creation time, when I asked you to select an edge of the sketch before invoking LinearArray tool.

The number of items should remain the same; the step should adapt to precisely fit 5 and 6 steps into the length of the edge. That's the behavior of SpanN mode.
