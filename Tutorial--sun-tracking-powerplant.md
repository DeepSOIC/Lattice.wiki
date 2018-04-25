# Lattice is deprecated

Please use [Lattice2](https://github.com/DeepSOIC/Lattice2/wiki) workbench instead. Original Lattice is here only for backward compatibility.

This is an old tutorial. It can work in Lattice2, but a few things were renamed, so you may have trouble finding them.

***


[[solar_plant_tutorial/goal.png]]

This tutorial covers a large number of lattice workbench tools. After going through the tutorial, you should learn, how to generate 2d arrays using 1d arrays, how to align a placement to a center of a face, how to populate arrays with shapes, how to use projection tool, and how to undo translational part of a placement.

It is assumed that you know, what a placement is, and that you are familiar with PartDesign workbench and general modeling in FreeCAD.

[Download FCStd project file](https://github.com/DeepSOIC/Lattice/raw/master/ExampleProjects/SolarPlant%204.FCStd)

# 0. Initial steps
First up, let's make the tower with light absorber target on top of it. Please make the tower yourself; general modeling is not part of this tutorial.

[[solar_plant_tutorial/00_01_tower.png]]

# 1. Generating 2d array where mirrors are to be placed
## 1.1. Define area.
First, outline the area where the array needs to be made.
Make a sketch on XY plane, draw a rectangle, close the sketch. There is no need to constrain the sketch, it can be left as-drawn.
[[solar_plant_tutorial/01_01_area.png]]<br>
!IMPORTANT! Draw the sketch by clicking the corners as shown on the picture. If you do it differently, matrix making step will behave a little different to the tutorial.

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
[[solar_plant_tutorial/02_01_02_theface.png]]<br>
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

Now, we begin to have quite a few objects in our model, so it's time to give names. Name the sphere we just placed "Apply-Sphere-Target". Name the matrix arrangement as "Apply-MirrorMatrixPositions". You can name other stuff as you like, but these names will be referred to later in the tutorial.

# 3. Constructing incoming and outgoing light directions for each mirror

## 3.1. Aiming at target

To position a mirror, first, one has to know, where the sun is, and where the target is, from the point of view of the mirror. Let's first aim at target.

Select "Apply-MirrorMatrixPositions", then "Apply-Sphere-Target", and invoke 'Project Array' command. At first, it might look like the placements disappeared. But if you look at our sphere, you will notice that the array was projected onto the surface of sphere.
[[solar_plant_tutorial/03_01_01_onsphere.png]]
Great, that's what the command is naturally expected to do, but not what we want. So (you should have guessed already) we need to modify properties of projection feature.

Set 'Orient Mode' property to 'along gap', and 'Position Mode' to 'keep'. Now we are talking!
[[solar_plant_tutorial/03_01_02_keep.png]]<br>
Name the oriented matrix "Project-aimAtTarget".

## 3.2. Aiming at Sun

### 3.2.1 defining the Sun
Let's put the sun sphere... no, wait! I hear you saying: the Sun is waay to far to be placed in our model. Well, of course we can put the real sized model of Sun, but I don't like the idea.

Because the sun is essentially infinitely far, all the directions aiming at the Sun should be equal. So let's just define a direction of sunlight flow, and use it to derive directions at the locations of the mirrors.

So, add a new custom placement. Adjust marker size, and edit its placement property. Click on the triple-dot button in Placement property editor, a nice task dialog will pop up.

Raise the placement above the tower by editing its Z coordinate. Then, switch  orientation mode to Euler angles, and enter some values to yaw and pitch. A nice setup, used in my model: yaw = 120 degrees, pitch = 60.<br>
[[solar_plant_tutorial/03_02_01_01_sunlight.png]]<br>
Name the placement "Plm-Sunlight".

### 3.2.2. Aiming the matrix at the sun
Let's now construct a reversed placement, that points to the Sun, not away from the sun like "Plm-Sunlight" does. For that, add a new custom placement, set its orientation to be rotated 180 degrees around Z axis. Leave it at the origin. Name the new placement "Plm-XReverser".

Now, populate Plm-Sunlight with the reverser placement (use Apply command). Now you should have effectively reversed Plm-Sunlight. Unhide PlmSunlight to verify. You should get this:<br>
[[solar_plant_tutorial/03_02_02_01_pointtosun.png]]<br>
Name it "Apply-AimAtSun".

So, all that's left to do is to replace the orientations in the matrix with the one from "Apply-AimAtSun". You may have thought that another Apply is required. But since our "Apply-AimAtSun" placement contains translation component, the matrix will shift. That's unwanted, so we need to get rid of the elevation.

There is no direct command to just get rid of translation, but Inverse feature can be set up to do that. So, select "Apply-AimAtSun", and invoke 'Lattice Invert' command. In properties, set 'Orient Mode' to 'keep', and 'Translate Mode' to 'reset'. You should get a placement at the origin, which is buried under the tower. Hide the tower to see it.
[[solar_plant_tutorial/03_02_02_02_buried.png]]<br>

Now, populate the matrix (which is hidden - dig out the matrix that has no orientations) with the placement we just made. You should get this (if you hide "Project-aimAtTarget"):
[[solar_plant_tutorial/03_02_02_03_oriented.png]]<br>
Name this array "Apply-MatrixAimAtSun"

# 4. Constructing mirror directions.
We had constructed two matrices: one pointing to the Sun, and one point to the target on top of the tower. Now we are going to combine these two matrices to obtain mirror orientations.
[[solar_plant_tutorial/04_01_aimedmess.png]]

Given incoming and reflected directions, what is the direction of the mirror? The mirror's normal should bisect the angle formed by the rays, as dictated by law of reflection. There is no direct command to do that in Lattice workbench (although placement averaging mode of Compose feature is rather close to what we are after...).

We have already learned that we can align to center of mass of objects. And if we construct two rays as lines, their center of mass happens to lie on bisect line, which is just what we need.

I will not bore you with each and every step, let's go forward a bit quicker.<br>
1. Make a short Part Line along X direction, starting from origin. 3 mm was good for my model. The length should be less than distance between matrix elements, to ensure projection feature to be created later correctly finds the respective center of mass.<br>
2. Populate matrix aimed at target ("Project-aimAtTarget") with the line.<br>
3. Populate matrix aimed at the Sun ("Apply-MatrixAimAtSun") with the line.<br>
4. Part Fuse the two arrays of lines, to connect the V-shapes that were just formed.<br>
5. Create a lattice array from the fusion. Use ArrayFromShape command. Modify 'Translate Mode' property to 'child.centerOfMass'.<br>
6. Make Part Vertex at the origin<br>
7. Populate the array made at step 5 with the Vertex. We have constructed centers of masses of rays.<br>
At this point, you should have got this:
[[solar_plant_tutorial/04_02_centersofmasses.png]]<br>
8. Dig out the un-oriented matrix "Apply-MirrorMatrixPositions", and aim the placement with Project feature at the centers of masses of V-shapes, just like was done in section '3.2.2. Aiming the matrix at the sun'.

When creating Project feature, Lattice will throw an error at your face. This is because selected combination (array and a set of vertices) can't be used with the default projection mode. Don't be scared, and hit 'Continue'. As you switch 'Orient Mode' to 'along gap', you'll get some result.

You should have got this:<br>
[[solar_plant_tutorial/04_03_mirrororients.png]]<br>
This is our final array to be populated with the actual mirrors.

# 5. Finishing steps.
# 5.1. Mirrors
So, time to draw a model of a mirror. The requirement is that mirror surface is centered at the origin, and its normal coincides with global X axis. I did it by revolving a sketch drawn on XZ plane around X axis.
[[solar_plant_tutorial/05_01_01_mirrormodel.png]]

And all that's left is to populate the array made in step 8 with mirror shape. Our powerplant is done!
[[solar_plant_tutorial/05_01_02_underground.png]]
But wait! Our mirrors are partially underground!! We don't want to dig a pit below each mirror when building the powerplant, right? 

What we need to do is raising the mirrors. But if we just raise the mirrors, they will come out of alignment. So, we should raise our original matrix, which is the base of all our alignment work. Doing that is super-easy: dig out the "Apply-MirrorMatrixPositions", and in its placement property, change Z. Sit back and watch, how our mirrors raise and realign!
[[solar_plant_tutorial/05_01_03_raised.png]]

# 5.2. Rays
Basically, we have already constructed the rays in section 4, when making orientations for mirrors. It is just that the lines were way too short. Let's repeat steps 1-3 from section 4, but now make the line longer. For my model, I used a 100mm-long line. Apply some colors, and you should have arrived to what looks very much like the picture at the very beginning of the tutorial!

[[solar_plant_tutorial/goal.png]]

I hope you have caught some of the concepts behind Lattice workbench. This tutorial is quite long, yet it didn't cover all the tools of Lattice workbench.

