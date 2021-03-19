The objective of this lab is to understand lift and drag on an airfoil. You will be provided with the experimental data of the surface pressure measurements and force sensor measurements. You will also be guided through the Qblade simulation. You will compare the simulation and experimental results and determine the lift and drag characteristics. You will need to understand the pressure distribution around an object in a flow field and how it relates to the generated lift.

# Background
## Terminology

<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/Airfoil1.png" width="700">  
</p> 

<p align="center"> Figure 1.1 - Airfoil. </p>

-	The **leading edge** of an airfoil is the portion that meets the air first.   
-	The **trailing edge** is the sharp edge at the back of the airfoil.  
-	The **chord line** is an imaginary straight line drawn through the airfoil from its leading edge to its trailing edge.   
-	The **camber line** is the characteristic curve of the airfoil. It is always halfway between the upper and lower surfaces of the airfoil. The **max camber ratio** is the ratio of the maximum distance between the camber and chord line to the chord length.  
-	The **angle of attack** or ![](https://github.com/d008/MAE224/blob/master/equations/alpha.png) is the angle formed by the chord line and the flow direction.  
-	The **thickness** is the distance between the upper and lower surfaces. The **thickness ratio** is the ratio of the maximum thickness to the chord length.  

## Theory
The aerodynamic force on an airfoil is the result of redirecting fluid momentum. For example, a typical airfoil in flow (Figure 1.2) will exert a force, redirecting the incoming flow downward. Consequently, the flow will exert an equal and opposite force on the airfoil which we can decompose into tangential and perpendicular components relative to the incoming flow. The tangential component of the aerodynamic force is called _drag_ and the perpendicular component is called _lift_.   

Streamlines deflected over the top of the airfoil experience a higher velocity than streamlines under the bottom of the airfoil. From Bernoulli’s equation, we know that this velocity difference will manifest itself as a pressure difference between the top and bottom surfaces. Integrating the net pressure forces along the airfoil surface is one way to calculate the lift and drag force on the airfoil. The shape of the airfoil and the angle of attack determine the amount of lift and drag. 

Another factor that contributes to the lift and drag forces is the boundary layer, which we have discussed in Lab 3. In the boundary layer, air viscosity resists the shearing, giving rise to a shear stress called at the airfoil's surface called skin friction drag. In most cases, the boundary layer is naturally turbulent, which increases the skin friction drag. Compared to the predictions by inviscid flow theory, the attached boundary layer reduces the lift by a modest amount and also modifies the pressure distribution on the surface. For relevant details, please refer to [wiki](https://en.wikipedia.org/wiki/Lift_(force)#Boundary_layer_and_profile_drag). The contribution from the boundary layer cannot be quantified by the integration of net pressure forces alone. 

<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/Airfoil2.png" width="600">  
</p> 

<p align="center"> Figure 1.2: Lift and drag forces on an airfoil.</p>

Lift is typically expressed in terms of the “lift coefficient”. This is a non-dimensional parameter, similar to the friction factor in Lab 2. The “lift coefficient” is defined as:  

<p align="center">
<img src="https://github.com/d008/MAE224/blob/master/equations/lab4%201.png">  
</p>

Where L is the total lift force, ![](https://github.com/d008/MAE224/blob/master/equations/rho.png) is the density, U is the freestream velocity, c is the chord length, and s is the span of the airfoil. The lift coefficient is related to but separate from the "section lift coefficient"

<p align="center">
<img src="https://github.com/d008/MAE224/blob/master/equations/lab4%202.png">  
</p>

which is given for an infinite (or 2-D) airfoil. If we assume that our 3-D, real life airfoil acts like a 2-D airfoil then ![](https://github.com/d008/MAE224/blob/master/equations/lab4%203.png). Without delving too far into the theory, a 3-D airfoil is influenced by having a finite span where tip vortices form and cause the velocity distribution along the wing to deviate from the 2-D case. **Be careful which lift coefficient you are dealing with!**

For a given airfoil and flow conditions, a typical plot of lift coefficient versus angle of attack can be seen in Figure 1.3. For thin profiles at low angles of attack, the section lift coefficient predicted by potential flow theory is approximately ![](https://github.com/d008/MAE224/blob/master/equations/lab4%204.png). The slope of ![](https://github.com/d008/MAE224/blob/master/equations/2pi.png) is a very good approximation. The major difference between potential flow theory and real life flows is the effect of viscosity, characterized by the Reynolds number, which you know from the second lab. As can be seen, lift increases with angle of attack until a maximum point beyond which a dramatic decrease is observed due to a phenomenon known as stall (or separation). Physically, stall is flow separation caused by the inability of the flow to withstand the adverse pressure gradient along the top of the airfoil (see Figure 1.3).  

<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/Airfoil3.png" width="200"> 
<img src="https://github.com/mkfu/MAE224/blob/master/images/Airfoil4.png" width="200">
</p> 

Figure 1.3: Lift coefficient versus angle of attack and the flow separation. Note that the top right airfoil has zero angle of attack, and the bottom right is a stalled airfoil.  

In addition to the lift force (which often is the reason we use an airfoil), we need to worry about the drag force. The drag on an airfoil can be decomposed into two main sources – viscous shear and pressure: 

* Viscous drag comes from “fluid friction” between the fluid and the surfaces due to the effect of viscosity (no-slip at the wall). This friction is associated with the development of boundary layers, and depends on the Reynolds number. This component also affects the total lift on the airfoil and the pressure distribution on the surface. 

* Form drag or pressure drag results from the pressure difference between the forward and rearward-facing  areas of the airfoil. This drag is responsible for the significant increase in drag around stall as the flow separates from the airfoil, resulting in an unbalanced pressure distribution.  

Similar to the lift coefficient, drag can be expressed in terms of the “drag coefficient” given by  

<p align="center">
<img src = "https://github.com/d008/MAE224/blob/master/equations/lab4%205.png">  
</p>

where D is the drag force. A typical plot of drag coefficient versus angle of attack can be seen in Figure 1.4. 
 
<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/ClCd1.png" width="300">  
</p> 

<p align="center"> Figure 1.4: Drag coefficient versus angle of attack. </p>
  
To calculate the lift and drag coefficients to study airfoils, one is interested in finding the flow pattern and pressure distribution. A method to achieve this is called the Joukowski transformation (fun fact: the name of the man who determined this transformation is actually spelled [Zhukovsky](https://en.wikipedia.org/wiki/Nikolay_Yegorovich_Zhukovsky)). This is a mathematical trick (using complex analysis). Basically, it is relatively easy to know the velocity and pressures for a flow around a cylinder in potential flow. Through a mapping function that converts a circular cylinder into a family of airfoil shapes, we can find the velocities and pressures around a certain type of airfoil, and then compute the lift and drag. The computations are difficult to perform by hand, but can be solved quickly on a computer. If you want to learn more, please refer to ([NASA](http://www.grc.nasa.gov/WWW/k-12/airplane/map.html)) .

<p align="center">
<img src = "https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Lab4%20images/pressdis.jpg" width="300">  
</p>

<p align="center"> Figure 1.5: Pressure distributon along the airfoil shapeline</p>

Figure 1.5 shows the pressure distribution along the airfoil shapeline, from which you can understand the sources of lift and drag more easily. Please also think about the streamlines and the velocity profile around the airfoil according to Bernoulli's equation. Finally, the coefficient of pressure is defined the following way:

<p align="center">
<img src = "https://github.com/d008/MAE224/blob/master/equations/Cpress_eqn.png">  
</p>


# Procedure

This lab will occur in four different parts, and each group member can assume different parts to work together. The four components are Qblade simulation of a cylinder and an airfoil in the wind tunnel, and processing their experimental data. You will be comparing the simulation and experimental results to see the effects of shape on lift and drag, and the difference between real experiments and simulations. 

## Experiment: Airfoil

<p align="center">
<img src="https://github.com/d008/MAE224/blob/master/images/Airfoilexp.png" width="400">  
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Lab4%20images/Pressure_tap.png" width="400">  
</p>

<p align="center">
Figure 2.1: Airfoil in the wind tunnel (Left) and Positions of pressure taps (Right) by Mike.  
</p>


The airfoil was mounted into a wind tunnel like the picture shown above. 

<!--The data you will be using was obtained in a pressurized wind tunnel. Therefore, you cannot assume that the density is constant across all data. Instead, the density at each measurement point is provided in the data. --> 

The chord of the airfoil is 30.5 cm, the thickness is 5.6 cm, and the span is 47 cm (roughly corresponding to the NACA 0018 profile). The airfoil is hollow and contains 30 pressure taps along the body, as shown in the right figure. Using these pressure taps, you can collect the pressure data at each position and integrate them into lift and drag forces, from which the coefficients of lift and drag could be roughly determined.

Since the data collection procedure is similar to what we did in Lab3, you will be provided with the experimental data collected in the following procedure. Here is how your TA collected the data:

1. Write the MATLAB code to get the pressure data from 30 pressure transducers via Photon at the same time. The MATLAB files can be accessed [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/tree/main/Lab4/MATLAB_Scripts).

```MATLAB
%Name of the photon inside the airfoil
name = 'MRSAIRFOIL'; 
%Access token
atoken = 'e9cf36b5a026caed895292f11d0d2cb7e201fd12'; 

g = Photon(name,atoken);

[pt,pb,aoa] = g.mrsairfoil; % This command collects the pressure data in pt (pressure top), pb (pressure bottom) and angle of attack (aoa) from a gyro sensor embedded in the airfoil. 
%In real experiments, there is actually a for-loop to execute this command multiple times.

```
2. Turn on the wind tunnel. Start at the minimum speed. Manually set the airfoil to be at aoa of 0 deg. (Unlike Lab3, no servos are installed and the aoa of the airfoil can only be adjusted manually.) 

3. Increase aoa monotonically, and take 5 measurements from photon each time the aoa is increased. There is a huge force sensor below suppporting the airfoil with two connecting rods, as can be seen in the airfoil figure. The force data (in gram), including drag (horizontal component) and lift (vertical one) are taken simultaneously with a Labview Program developed by Mike. Since the airfoil we are using is symmetric, only one side is measured, which is the one shown in the above airfoil figure.

4. After finishing all the measurements for that speed, manually change to another higher speed and repeat all the measurements twice.

5. Data format: you will be provided with two kinds of data.

One is from MATLAB. The name indicates the speed (Speed1: 4.5m/s, Speed2: 5.5 m/s, Speed3: 8.4 m/s) and it contains [aoa from gyro sensor, pressure tap1, pressure tap2, ..., pressure tap30], 31 data in the column. Pressure taps 1 to 16 are on the top and 17-30 are on the bottom. 5 measurements are taken each time aoa is changed manually, but unfortunately, the aoa data from the gyro sensor always exhibit some uncertainty. It is recommended that the aoa data are averaged for these 5 measurements. **Measured pressure is gauge pressure.**

The other one is from the huge force sensor. The folder name indicates the speed and the file name indicates the angle where the measurements are taken. The angle is input manually by reading the data from the gyro sensor. The force measurements and the pressure measurements above are taken simultaneously. So each file here corresponds to 5 measurements in the matrix above. **Please ignore the Velocity column (the 3rd column) in the txt files.**

Units: aoa in deg, pressure in Pascals (Pa), and force in gram (g).

### Matlab Code to help with Pressure Integration

We have a MATLAB function called `airfoil_normals.m`, which again, can be found [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/tree/main/Lab4/MATLAB_Scripts). This function has the following format:

```MATLAB
[ xn, yn, u, v ] = airfoil_normals( aoa );
```

`aoa` is the input aoa for the airfoil (from saved data). The function returns 4 vectors: `xn` and `yn` are the x and y locations of the pressure taps given from the leading edge of the airfoil and cylinder. `u` and `v` are the surface normals at those locations. Each function also generates a plot of the body with the associated surface normals, note that flow is from left to right (as it should be). You will need the information about the surface normals in order to integrate the pressure distribution along the airfoil to resolve lift and drag. **The function of the curve for the airfoil shape is also provided in the code of this function.**

### Questions
To answer the questions, discussion within the lab group or with instructors is strongly encouraged. Bonus will be given to valuable insights in the lab reports. 

1. Calculate the Reynolds number for each speed, taking air density to be 1.2 kg/m^3 and the characteristic length to be the cord length.

2. For speed3, choose 4 angles that spans the dataset. Calculate the coefficient of pressure at each point and plot its distribution profile for each angle in one figure. The position of each pressure tap can be found with the MATLAB function mentioned above. The easiest way is just to plot the distribution profile versus the pressure tap number. Bonus for plotting against the shape (Figure 1.5 shown above), or making x-cord to be the arc-length from the leading edge, or the projected position on the cord, or any other direct and clear visualization way.

3. For speed2, find the critical aoa, which is probably the stall position. Plot the pressure distribution on the top of the airfoil at an angle right before stall and another angle right after stall. Compare them, summarize the differences and explain why. 

4. To find the lift and drag coefficients, you will need to know the forces on the body. If the influence of the developed boundary layer on the airfoil is not strong, can you think of a way to determine the forces based on the pressures measured from the pressure taps? Remember, F = P*A, you cannot directly sum up the pressure as the force! For each speed (Speed 1-3), calculate the lift and drag coefficients from the pressure taps and plot them against aoa. Plot these 6 curves in two figures (lift and drag) with measured scattered points. Include the error bars for aoa and these coefficients from averaging 5 measurements at each angle. Summarize your findings in terms of critical aoa, changing trends of drag and lift, their relative magnitudes and the effects of speed. 

5. For each speed, using the data from the force sensor, plot the lift and drag coefficients against aoa. It is better to use the averaged aoa with the error bar from Q4 rather than the angle in the txt filename, since these force data are measured simultaneously with the pressure taps. Choose one speed to compare the computed coefficients from the force sensor and pressure taps. Summarize the difference and explain the possible reasons.

6. "speed1R.mat" is collected in the same way as "speed1.mat" except that the measurements are performed starting from 30 deg to 0 deg. ("speed1.mat" and other data are measured from 0 deg to ~40 deg, see the steps 2 and 3 above). Plot the lift and drag coefficients against aoa, and compare with the plots of "speed1.mat". Maybe it is better to plot each coefficient in one figure, showing the comparison between "speed1.mat" and "speed1R.mat". Summarize the difference and explain why. (Hint: how flow detaches and re-attaches to the airfoil surface).

7. **Bonus**: Force data for another speed, "speed4" are provided in one txt file. During the measurements, aoa of the airfoil is increased manually and monotonically from 0 to ~40 deg. The changing speed is not uniform. So the time cannot give you any useful information. Can you provide a reasonable guess of the wind speed based on the data analysis above? Can you also provide a way to infer the critical aoa? 




1.  What happens to the lift at zero angle of attack? Why?
2.  The lift appears to decrease at a certain angle of attack, why do you think this is the case?
3.  The drag increases also, why is this? Are these two phenomena related?
4.  Given the above, why is a plot of the lift and drag coefficients useful?
5.  Where do you suppose most aircraft operate in terms of angle of attack?
6.  Stunt planes are capable of flying upside down. How is this possible?
7.  Why is the pressure coefficient never higher than 1 (although it can be much lower than -1)?



### Questions



For each velocity, make a plot showing the lift and drag coefficients as a function of angle of attack from pressure transducers and from force sensors. Specify the Reynolds number of each plot. Include error bars. Is this what you expected? Are they measuring the exact same things? What accounts for the difference between the drag from pressure and the drag from the force sensor?

Make one plot showing only the lift and drag coefficients from the pressure transducers for all three velocities.


<!-- Theory tells us that the slope of the lift curve in the attached region should be 2*pi, so that the function of the slope is c_L = 2 * pi * alpha. Choose a Reynolds number and fit a line to the data points in the attached flow region. What is the slope? Why is it not 2 * pi? What do the endplates have to do with this? (Hint: downwash!) -->

Error analysis:
What is the standard deviation in the velocity? In the density? Use these as your errors in velocity and density. Use a value of +- 25 Pa as the error in the pressure taps, and +- 2.5 N in the force sensor. Assume all other measurements have no error. Show error bars on lift and drag coefficients from pressure and force sensors in the three plots in which you compared the pressure sensors to the force sensors. Don't include error bars in the plot in which you compare the three Reynolds numbers.

You should, in your report, make a comparison between ![](https://github.com/d008/MAE224/blob/master/equations/Cp.png), ![](https://github.com/d008/MAE224/blob/master/equations/Cl.png) and ![](https://github.com/d008/MAE224/blob/master/equations/Cd.png), the direct force measurements, and the determinations made from the pressure taps.





## QBlade Simulation
Using the QBlade software, simulate the airfoil used in this lab 
1. 	Plot cL and cD versus alpha for three different Reynold’s numbers and compare it with the experimental data. In addition, make a Cp plot for 0 
        degrees and the critical angle for a given Reynold’s number.
2.	Determine the critical angle for each Reynolds number and plot this as a function of the Reynold’s number.
3.	Make a figure plotting cL as a function of Reynold’s numbers for alpha = 0 degrees, 5 degrees, critical angle.
4.	Now vary the thickness using the NACA 0018 profile as the starting point. For three thicknesses, plot cL and cD versus alpha.
5.	Vary the max camber ratio using the NACA 0018 profile as the starting point. For three ratios, plot cL and cD versus alpha.


## Lab Write-Up  

**Remember, you will be submitting a group report and an individual report. The group report will contain the abstract, introduction, experimental procedure, and results, and must be a maximum of 5 pages. The individual report will contain the discussion and conclusion, and should reference the results from the group section. This report must be a maximum of 2 pages.**

All lab manuals are to be emailed to mae224lab@gmail.com as a PDF. The group portion of the lab should have group member last names, group number, and lab number in the filename. For example: Novoselov_Meehan_Huang_Group51_Lab1.PDF

The individual portion should include your name, your group number, and your lab number. For example: Novoselov_Group51_Lab1.PDF

Your report is expected to include:  

### Abstract (10%)  
- A short paragraph summarizing your work, including the task and the results.   

### Introduction (15%)   
- Discuss the scientific concept of the lab.  
- Effectively present the objectives and purpose of the lab.

### Results (25%) 
- Pressure distributions for the airfoil.  
o	How did you calculate lift and drag from the pressure data?
- Lift and drag coefficient plots.
- Detailed findings.
- Include QBlade simulation figures

### Discussion (35%)
- Compare results from experiment and QBlade.  
- Discuss flow separations for airfoil.  
- Answer discussion questions for each part of the lab (see above in Lab Manual Procedure).  
- Error analysis.

### Conclusion (15%) 
- Summarize your **findings** (don’t just state what you did!).  