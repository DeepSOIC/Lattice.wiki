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

We are not yet ready to to have orientations, so we need to get rid of any orientation in the placements, as they will only complicate matters. Note that the markers are pointing to the left, against our global X axis. This is because by default, linear array items are oriented along array axis. This can be changed by modifying 'Orient Mode' property. Set it to None, so that we don't have any rotation components in the placements. After changing that, the markers should be oriented along global X axis, and the result will look like this:
[[solar_plant_tutorial/01_02_03_noneorient.png]]

Now, repeat the above steps for another edge of the Area sketch. Modify the number of occurrences to 6 ('Number Linear' property). The result should look like this:
[[solar_plant_tutorial/01_02_04_secondarray.png]]

### Let's have some fun! 
Open the area sketch for editing and drag stuff around. The arrays should adapt to changes to sketch, because parametric links to edges were established at creation time, when I asked you to select an edge of the sketch before invoking LinearArray tool.

The number of items should remain the same; the step should adapt to precisely fit 5 and 6 steps into the length of the edge. That's the behavior of SpanN mode.

## 1.3. Combine 2 linear arrays into a 2d array
Select LinearArray001, then LinearArray (order matters), and invoke Apply command. You may have been puzzled by the result. You may need to zoom out to see it. 
[[solar_plant_tutorial/01_03_01_matrixoff.png]]

The matrix arrangement was created, but where!? To answer why, I need to explain, what Apply does.

'Apply' tool populates placements that were selected SECOND with what was selected FIRST. Because both our arrays are translated to lie on the area, so each placement in the matrix ends up having been translated twice! That's why the matrix ended up somewhere in the galaxy far far away.

It may become more clear if I write the math expression:<br>
element_of_matrix = element_from_array_selected_second * element_from_array_selected_first<br>
(where elements are all placements, that only have translation parts)

To help with such situations, there is a special property called 'Keep Base First Item Pos'. When set to true, it treats the array being populated as if it is referenced from the first element of the array, rather than from the global origin.

So set the 'Keep Base First Item Pos' property to true, and observe the result, which is now better, but still not what we want.
[[solar_plant_tutorial/01_03_02_matrixstilloff.png]]

Why is it still off? Because the first item of LinearArray is not where the arrays meet! You may be wondering, how does one know, which element is the first? The easiest way to figure out is to select faces of the markers and observe face numbers in status bar. The marker that has the first three faces is the first placement.

So we are screwed. However, if you explore the other array, you'll notice that its first element is in the corner where the arrays meet - that's what we want! So, delete the matrix, and make the new one, by selecting LinearArray, then LinearArray001, and invoking Apply. Now, after setting 'Keep Base First Item Pos' property to true, you should (finally!) get the matrix arrangement covering the area outlined by sketch. Phew!
[[solar_plant_tutorial/01_03_03_matrixcorrect.png]]

### Alternative solution
I will leave this as a quick note with no explanation. The idea is to reverse the ordering of items in the array:

1. Delete the matrix<br>
2. Select at least to elements from the problematic array, and apply ArrayFilter to it in 'specific items' mode.<br>
3. In 'items' property of the filter, replace the existing string with "::-1" (without quotes). Now the array is reversed, and its first item is where the arrays meet, so<br>
4. make the matrix again

# 2. Placing target linked to the tower
To aim our mirrors, we need to know where the target is, so let's define it.

Requirements to our target are the following:<br>
* it must lie at the center of absorber pocket opening<br>
* it must be a sphere, or a point (both will be usable for placement projection tool)<br>
* it must be a stand-alone object. It can't be a part of the tower. <br>
* it must follow the tower if its dimensions or placement are modified.

The general idea is to extract the frame face, put a placement at its center of mass, and then populate that placement with a sphere.

## 2.1. Extract a frame face
The easiest way to extract that face is to use Draft Facebinder. But it's a Lattice tutorial, so we'll use the Lattice way of doing it.

First, select the tower and Downgrade it to Faces (not Draft Downgrade, but Lattice Downgrade - the parametric one). 

It may look like nothing has changed - the tower looks exactly as it did before, and is still in one piece. However, its internal structure has changed - the tower used to be a single solid, and now it is a compound of disconnected faces (still packed into one object). 

That can be verified by selecting the tower and invoking the Lattice Inspect tool. It should show the following:
[[solar_plant_tutorial/02_01_01_compoundoffaces.png]]

We need just one face. How do we get that face? Let's explode the compound to get every face as a separate object. Select the downgraded tower, and invoke Explode compound command. Now, you should be able to delete individual faces. Delete all but the one we need. You should get this:<br>
[[solar_plant_tutorial/02_01_02_compoundoffaces.png]]<br>
That face is still parametrically linked to the original tower. 

## 2.2. Placing a sphere at the center of mass of the face
Now, let's put a placement at the center of mass of the face. Select the face, and invoke 'Single Placement: linked to shape' command. You should notice a tiny marker dropped onto the ground, just where the global origin is.
[[solar_plant_tutorial/02_02_01_onground.png]]<br>
But that's not what we want. That placement is linked to Placement property of the face, which is zero. If you try moving the face by editing its placement, you should observe the marker move as well. What we want is a placement aligned to face's center of mass.

To align the placement to the center of mass, in placement's properties, change 'Translate Mode' property to 'child.CenterOfMass'. The placement should now follow the center of mass of the face. Easy!
[[solar_plant_tutorial/02_02_02_oncenter.png]]

You may be wondering, why is the marker of that placement so tiny? Well, it's sort of a bug. Size of markers is usually determined automagically from the size of the array. But for single placements, the size defaults to 1 mm. You can change marker size by editing 'Marker size' property. A value of 10 mm was good for my model.
[[solar_plant_tutorial/02_02_03_enlargemarker.png]]

So we have our placement aligned to the center of mass. All that's left to do is to place a sphere there! Go to Part workbench, and drop a sphere primitive (leave it centered at the origin). Select it, then the placement, and invoke Apply command. Done!
[[solar_plant_tutorial/02_02_04_sphere.png]]



