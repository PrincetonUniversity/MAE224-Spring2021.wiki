# Objectives
* Understand pressure measurement using manometer and how to measure velocity using a Pitot tube.
* Apply Bernoulli’s Equation in conjunction with the hydrostatic equation (manometer) to measure velocity of air discharging from your mouth (as if blowing out a candle)
* Compare with measurement of air speed using a hand-held anemometer. 

# Introduction

Pitot tube as a common way to measure air flow velocity is widely employed from F1 racing car to aircrafts.(See [wiki](https://en.wikipedia.org/wiki/Pitot_tube) for details.)

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/F11.jpg" width="300">  
</p> 

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/boeing777.jpg" width="300">  
</p> 

The principle of Pitot tube is based on Bernoulli's equation. As covered in the lab lecture, one way to derive Bernoulli's equation starts from applying Newton's second law to a tiny cylindrical element in the flow field, which will yield Euler's equation. By choosing the orientation of the cylindrical element to be streamwise, Bernoulli's equation could be obtained, which states that the sum of static pressure, dynamic pressure and gravitational potential is a constant along a certain streamline. The key underlying assumptions for Bernoulli's equation require the flow to be inviscid, incompressible and steady. Though these restrictions sound severe, Bernoull's equation is very useful.
<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/cylinder.png" width="600">  
</p> 

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/Bernoulli.png" width="300">  
</p> 

In future studies in fluid mechanics, another direct derivation from the famous [Navier-Stokes equation](https://en.wikipedia.org/wiki/Navier%E2%80%93Stokes_equations) will tell you Bernoulli's equation can also hold across streamlines for [irrotational flow](https://en.wikipedia.org/wiki/Vorticity). (See detailed derivation in [Smits](www.efluids.com/efluids/books/Smits_text_part1.pdf), Section A.14)

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/irrotationalpic.png" width="450">  
</p> 

To use a Pitot tube to measure the flow velocity, the most important part to recognize the stagnation point at the tip of the Pitot tube. The stagnation point indicates zero local velocity, and therefore Pitot tube actually measures the total pressure (also called stagnation pressure), which is the sum of static pressure (P<sub>1</sub>) and dynamic pressure (1/2ρV<sub>2</sub><sup>2</sup>) at the same height. 

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/pitot_tube_pic.png" width="350">  
</p> 

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/bernoulii12.png" width="300">  
</p> 

In our lab, a U-shaped tube connected to the Pitot tube is employed as our manometer to measure pressure. The stagnation point is at the tip of the tiny metal tube. By combining the hydrostatic equations and Bernoull's equation, velocity of the air flow blown from the larger tube can be calculated using the following equation after some proper approximations, where Δh is the height difference in the liquid manometer.

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/pitot_tube.jpg" width="500">  
</p> 

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/lab2 images/airspeedeqn.png" width="300">  
</p> 


# Lab Equipment


1. **Liquid Manometer**. A liquid manometer is an inexpensive and common differential pressure measurement device, which includes a U-shape tube filled with some liquid of known density. One end of the tube is connected to an area of unknown pressure and the other end left open to the atmosphere or connected an area where the pressure is known. Given the height difference between two liquid surfaces Δh, the pressure difference at two surfaces, Δp, can be obtained as


Δp  = ρ g Δh,


​	where ρ is the density of liquid and g is acceleration of gravity.

2. **Pitot Tube**. (From Smits. P.84) "The Pitot tube (named after the French scientist and engineer
   Henry Pitot, 1695-1771) is perhaps the simplest and most useful fluid flow instrument ever devised. By pointing the tube directly into the flow and measuring the difference between the pressure sensed by the tube and the pressure in the surrounding air flow, the Pitot probe can provide a very accurate measure of the velocity."
3. **Anemometer**. An anemometer is a device used for measuring wind speed and direction. Depending on the availability of the equipment, you may (or may not) receive a hand-held anemometer for measuring the air velocity and comparing with results from pitot tube.

# Lab Worksheet

The [worksheet](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab2/Lab%202%20Worksheet.docx) document contains three parts. Part I and Part II contain conceptual questions and questions based on equipment and observation, and should be completed before conducting the formal experiment; Part III contains instructions for the experiment and related questions.

# Lab Lecture Slide
Here are the [slides](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab2/Lab2PitotTube_WB.pptx) for the lab lecture on Monday.
