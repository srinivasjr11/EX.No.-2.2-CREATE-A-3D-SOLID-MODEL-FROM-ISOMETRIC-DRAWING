# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :15-10-2026

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING


AIM:
To create a 3D model from the given isometric drawing using fusion 360 tool.


REQUIREMENTS:
1.	Autodesk fusion 360
2.	Windows 10
3.	16 GB of RAM (integrated graphics recommend 1 GB or more) 4.(2.5 Mbps) or faster download; 500 Kbps or faster upload



Procedure
Step 1: Environment Setup
1.	First, open the CAD software and create a new Part File (.prt or .sldprt).
2.	Set the unit system to MMGS (Millimeter, Gram, Second).


Step 2: Modeling the Base Plate
1.	Select the Top Plane and open a new sketch.
2.	Draw two circles with a diameter of 16 mm (Ø16), keeping them equally spaced along the centre axis.
3.	Draw concentric outer arcs with a radius of 18 mm (R18) and maintain the given spacing of 56 mm between the circle centres.
4.	Connect the outer arcs using tangent lines to form the slot-shaped base outline.
5.	Finally, use the Extrude Boss/Base command to extrude the sketch upwards to a height of 8 mm.
 
 
<img width="972" height="604" alt="image" src="https://github.com/user-attachments/assets/864d3c86-5a96-411a-8523-11352fef3e70" />







Step 3: Modeling the Vertical Block


1.	Select the top surface of the base plate and create a new sketch.
2.	Draw a rectangle with a width of 40 mm and a thickness of 10 mm.
3.	Set the height of the vertical block to 32 mm above the base plate.
4.	Apply Extrude Boss/Base to create the solid vertical support.
 
 
<img width="972" height="329" alt="image" src="https://github.com/user-attachments/assets/bc3c2d19-32b6-4339-8fd8-893d960ffbf3" />





Step 4: Creating the Triangular Support Rib (Stiffener)
1.	Select the Right Plane or the centre symmetry plane of the part.
2.	Create a sketch and draw a right-angled triangle connecting the vertical block to the top surface of the base plate.
3.	Select the Rib Feature or Extrude Mid-Plane option.
4.	Set the rib thickness to 12 mm.
5.	Click OK to create the triangular support rib. 6.


<img width="963" height="462" alt="image" src="https://github.com/user-attachments/assets/55bdf30d-339f-40f6-8ee9-1ef39604d915" />

 
Step 5: Modeling the Upper Cantilever Arm
1.	Select the front face of the vertical block and create a new sketch.
2.	Draw a rectangle with the following dimensions:
○	Extension length: 32 mm
○	Height/Thickness: 10 mm
○	Width: 40 mm
3.	Make sure the arm extends horizontally forward from the vertical block.
4.	Apply Extrude Boss/Base to create the solid horizontal cantilever arm.
5.	Click OK to complete the feature.

Step 6: Modeling the Upper Cylindrical Boss & Center Hole
1.	Select the top surface of the upper cantilever arm and create a new sketch.
2.	Draw a circle of diameter 30 mm (Ø30) at the front end of the arm.
3.	Apply Extrude Boss/Base and extrude the circle upwards by 10 mm.
4.	Select the top face of the new cylinder and create another sketch.
5.	Draw a concentric circle of diameter 20 mm (Ø20).
6.	Select Extruded Cut and set the end condition to Through All.
7.	Click OK to create the central hole.

<img width="971" height="509" alt="image" src="https://github.com/user-attachments/assets/8d13591f-25c2-48a1-8cb2-afb0f773f050" />
 


Step 7: Final Inspection & File Saving
1.	Check the Feature Tree to ensure all features are properly created and sketches are fully constrained.
2.	Verify all dimensions with the original engineering drawing.
3.	Apply the required appearance or material, such as Magenta/ Purple colour, if needed.
4.	Check the final 3D model from different views to ensure there are no errors.
5.	Click File → Save As.
6.	Enter the file name as Mechanical_Bracket.SLDPRT.
7.	Select the required folder and click Save.


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

Output:
<img width="965" height="713" alt="image" src="https://github.com/user-attachments/assets/5d01192d-6a5a-458b-a680-963f0283eacf" />


<img width="975" height="676" alt="image" src="https://github.com/user-attachments/assets/ab3b265e-4067-4fe2-bc97-997dfd72bfb2" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.


