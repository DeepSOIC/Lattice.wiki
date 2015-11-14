# What is placement
Placement is a transform of movement and reorientation.

Translation (aka position) is lateral translation of an object without changing its orientation. Rotation (aka orientation) is rotation of the object as a solid. Placement is the combination of two.

In FreeCAD, most objects have a Placement property. This property is changed when the object is moved around. In Edit->Placement, Edit->Alignment, Draft Move, and other commands that move objects do that by altering Placement properties of objects.

Placement property sets the extra transformation applied to the object compared to what was yielded by the operation that made the object (1). Placement of zero doesn't mean that the actual object is at the origin (centered, or started, or whatever) - it can still be anywhere. Placement is additional transformation.

(1) Not always so; this is the situation in Part workbench. PartDesign handles placement differently, Draft Clone also doesn't really obey this rule.
# Placement marker
# Chaining placements, inverse placement
# Applying a placement
