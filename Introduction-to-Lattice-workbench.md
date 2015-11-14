# What is placement
Placement describes how a solid object can be moved in free air.
## Placement is translation and reorientation.

Translation (aka position, aka movement) is lateral translation of an object without changing its orientation. Rotation (aka orientation) is rotation of the object as a solid. Placement is the combination of two.

In FreeCAD, most objects have a Placement property. This property is changed when the object is moved around. In Edit->Placement, Edit->Alignment, Draft Move, and other commands that move objects do that by altering Placement properties of objects.

## Placement is a transformation

Placement property sets the extra transformation applied to the object compared to what was yielded by the operation that made the object (1). Placement of zero doesn't mean that the actual object is at the origin (centered, or started, or whatever) - it can still be anywhere. Placement is additional transformation.

Since placement is a transformation, it is convenient to write it as a mathematical transformation function:

placed_object = Placement(original_object)

## Translation is applied after rotation

As was noted before, a placement is a combination of translation and rotation. In FreeCAD, translation is applied after orientation, like so:

placed_object = Translate(Rotate(original_object))

To avoid writing tons of parenthesis, matematicians often use the notion of operators and products, so the above equation is written as:

placed_object = Translation\*Rotation\*original_object

It is convenient to read such expressions back-to-front to simplify understanding them: original_object is first rotated, then translated, which yields the placed object.

## Order of application matters

Note that the product in the above equation cannot be rearranged like product of numbers. It is not allowed to mix the terms order in the equation (2). Just remember that Translation\*Rotation\*original_object actually means Translate(Rotate(original_object)). 

(1) Not always so; this is the situation in Part workbench. PartDesign handles placement differently, Draft Clone also doesn't really obey this rule.
(2) Translations actually can be mixed: Translation1\*Translation2\*Rotation is the same as Translation2\*Translation1\*Rotation, but is not the same as Translation1\*Rotation\*Translation2.

## Placement defines local coordinate system
Applying placement to an object is equivalent to reconstructing the object in local coordinate system. Location of the origin of that local coordinate system is the Translation part of Placement, and the way axes directions change is described by Rotation part of placement.

[[placement_local_axes.svg]]

A vector (a point) in local coordinate system and the same vector (point) in global coordinate system  are written by the same equations:

vector_in_global = Translate(Rotate(vector_in_local))

vector_in_global = Translation\*Rotation\*vector_in_local

# Placement marker
# Chaining placements, inverse placement
# Applying a placement
