# Objectives
* Understand static equilibrium, buoyancy
* Apply stability criteria for floating objects and compare theoretical and experimental results

# Introduction

Perhaps you've been to a swimming pool. Maybe you played catch with your friends. Perhaps you tried to push the ball under the water, but encountered resistance. If so, you encountered buoyancy! 

The buoyancy force 
(![](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Fbuoy.png) (![](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Fbuoy.png | width=200))
(![](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Fbuoy.png =250x250))

<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Fbuoy.png" data-canonical-src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Fbuoy.png" width="200" height="400" />
for an object is the weight of the liquid displaced by it. For a fully submerged object, the displaced volume (![](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Vdisp.png)) is the same as the volume of the object. Buoyancy is a direct consequence of hydrostatic pressure; the bottom of an object experiences greater pressure than the top. A pressure applied over an area is a force, and that force is buoyancy!

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/BuoyancyEquation.png" width="300">  
</p> 

Where (![](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/rhoL.png)) is the density of the surrounding liquid and (![](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/g.png)) is the gravitational acceleration (9.8 m/s^2).

The stability of fully submerged objects is governed by the relationship between the center of buoyancy (the centroid of the volume) and the center of gravity. (a) If the center of gravity is below the center of buoyancy, when the object is slightly rotated (suppose a fish bumps into it) a restoring moment results and returns the sphere to the position shown. (b) If the center of buoyancy and the center of gravity coincide, the sphere may continue to rotate after the fish bumps into it (neglecting viscous dissipation). (c) If the center of gravity is above the center of buoyancy, as soon as the fish bumps into the sphere, a destabilizing moment forms.  The sphere will not return to its original position. 

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/SubmergedSphereStability.png" width="300">  
</p> 

<p align="center">
<figcaption>Figure 1: (a) For a submerged object to be stable, the center of gravity must be below the center of buoyancy. (b) If the center of gravity and the center of buoyancy coincide, the object is said to be neutrally stable. (c) If the center of gravity is above the center of buoyancy, the submerged object is unstable. After a small perturbation, a moment couple forms and causes the object to rotate further away from the original (unstable) position.  Image from Crowe and Elger, Fluid Mechanics.</figcaption>
</p>

The stability of a floating object is a little more complicated. This is because the center of buoyancy can change if the object starts to rotate. For example, when the ship shown below takes a small angle of heel, the volume marked out by triangle AOB exits the water, and the volume marked out by triangle EOD enters. The center of buoyancy shifts rightward as a result. This can create a restoring (righting) moment. 

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/ShipTakesHeel.png" width="300">  
</p> 

<p align="center">
<figcaption>Figure 2: The stability of a floating object is a little more complicated. In the image on the right, the center of buoyancy is below the center of gravity. One might (mistakenly) conclude the ship is unstable. In the image on the right, the ship has taken a small angle of heel (it rotated). As a result, the center of buoyancy shifted! Image from Crowe and Elger, Fluid Mechanics.</figcaption>
</p>

The original line of action of the buoyancy force and the new line of action intersect at what is called the metacenter -- point M in the image. The location of point M determines the stability of the object. If it is below the center of gravity, the object is unstable. (It helps to think about the moment formed by the buoyancy force and gravity. Does it resist further rotation?)

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/TrigDiagram.png" width="300">  
</p> 

<p align="center">
<figcaption>Figure 3: Reference this image for the stability equation below. Top: the waterline area element dA is in the plane of the surface of the water. Bottom: the location of point M (the metacenter) relative to point G (the center of gravity) determines the stability of a floating object.  Image from Crowe and Elger, Fluid Mechanics.</figcaption>
</p>

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/MH.png" width="300">  
</p> 

We will go over the derivation of this stability criterion during lab lecture. Note that the distance between points G and M is called the metacentric height. If the metacentric height is positive, the object is stable. 

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/CS.png" width="300">  
</p> 


# Lab Instructions
This [document](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab1/Floating%20Iceberg%20Lab%20Instructions.docx) contains concept questions, useful formulae, and an example calculation.  Review the example calculation before starting the worksheets.

## Week 1 - Worksheet
During the first week of the lab, complete this [worksheet](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab1/Lab1_Week1_ShapeTable.docx). This worksheet requires you to predict the stability of several shape orientations.

## Week 2 - Worksheet
During the second week of the lab, complete this [worksheet](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab1/Lab1_Week2_ShapeTable.docx). This worksheet helps you organize your observations and compare them with your predictions from Week 1.

## Physics Today Iceberg Article
Please download and read this [article](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab1/Tip_of_the_iceberg_edited.pdf) from Physics Today to answer concept question 2.