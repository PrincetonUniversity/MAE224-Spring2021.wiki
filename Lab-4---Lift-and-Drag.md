The objective of this lab is to understand lift and drag on an airfoil. You will be provided with the experimental data of the surface pressure measurements and force sensor measurements. You will also be guided through the Qblade simulation. You will compare the simulation and experimental results and determine the lift and drag characteristics. You will need to understaplease nd the pressure distribution around an object in a flow field and how it relates to the generated lift.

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

For a given airfoil and flow conditions, a typical plot of lift coefficient versus angle of attack can be seen in Figure 1.3. For thin profiles at low angles of attack, the section lift coefficient predicted by potential flow theory is approximately ![](https://github.com/d008/MAE224/blob/master/equations/lab4%204.png). The slope of ![](https://github.com/d008/MAE224/blob/master/equations/2pi.png) is a very good approximation. The major difference between potential flow theory and real life flows is the effect of viscosity, characterized by the Reynold's number, which you know from the second lab. As can be seen, lift increases with angle of attack until a maximum point beyond which a dramatic decrease is observed due to a phenomenon known as stall (or separation). Physically, stall is flow separation caused by the inability of the flow to withstand the adverse pressure gradient along the top of the airfoil (see Figure 1.3).  

<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/Airfoil3.png" width="200"> 
<img src="https://github.com/mkfu/MAE224/blob/master/images/Airfoil4.png" width="200">
</p> 

Figure 1.3: Lift coefficient versus angle of attack and the flow separation. Note that the top right airfoil has zero angle of attack, and the bottom right is a stalled airfoil.  

In addition to the lift force (which often is the reason we use an airfoil), we need to worry about the drag force. The drag on an airfoil can be decomposed into two main sources – viscous shear and pressure: 

* Viscous drag comes from “fluid friction” between the fluid and the surfaces due to the effect of viscosity (no-slip at the wall). This friction is associated with the development of boundary layers, and depends on the Reynold's number. This component also affects the total lift on the airfoil and the pressure distribution on the surface. 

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
  
<p align="center">
<img src = "https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Lab4%20images/pressdis.jpg" width="300">  
</p>

<p align="center"> Figure 1.5: Pressure distributon along the airfoil shapeline</p>

Figure 1.5 shows the pressure distribution along the airfoil shapeline, from which you can understand the sources of lift and drag more easily. Please also think about the streamlines and the velocity profile around the airfoil according to Bernoulli's equation. Finally, the coefficient of pressure is defined the following way:

<p align="center">
<img src = "https://github.com/d008/MAE224/blob/master/equations/Cpress_eqn.png">  
</p>

To calculate the lift and drag coefficients to study airfoils, one is interested in finding the flow pattern and pressure distribution. A method to achieve this is called the Joukowski transformation (fun fact: the name of the man who determined this transformation is actually spelled [Zhukovsky](https://en.wikipedia.org/wiki/Nikolay_Yegorovich_Zhukovsky)). This is a mathematical trick (using complex analysis). Basically, it is relatively easy to know the velocity and pressures for a flow around a cylinder in potential flow. Through a mapping function that converts a circular cylinder into a family of airfoil shapes, we can find the velocities and pressures around a certain type of airfoil, and then compute the lift and drag. The computations are difficult to perform by hand, but can be solved quickly on a computer. If you want to learn more, please refer to ([NASA](http://www.grc.nasa.gov/WWW/k-12/airplane/map.html)).

A good tool to use is http://airfoiltools.com/airfoil/ which provides definitions for NACA profiles and provides the coordinates for a desired airfoil.

# Procedure

This lab will occur in two different parts, and each group member can assume different parts to work together. The twocomponents are QBlade simulation of an airfoil in the wind tunnel, and processing their experimental data. You will be comparing the simulation and experimental results to see the effects of shape on lift and drag, and the difference between real experiments and simulations. **For the first week, please do QBlade simulation (the last part) first.** You can find the shape of the airfoil we are using in the following paragraph and refer to the session called QBlade Simulation for instructions. 

## Experiment: Airfoil

<p align="center">
<img src="https://github.com/d008/MAE224/blob/master/images/Airfoilexp.png" width="400">  
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/Lab4%20images/Pressure_tap.png" width="400">  
</p>

<p align="center">
Figure 2.1: Airfoil in the wind tunnel (Left) and Positions of pressure taps (Right) by Mike.  
</p>

<p align="center">

<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab4/whole_airfoil.jpg" width="300">  
</p>

<p align="center">
Figure 2.2: Airfoil (top, USB cord is only for charging) with the huge force sensor (the blue one in the bottom).
</p>

The airfoil was mounted into a wind tunnel like the picture shown above. 

**The chord of the airfoil is 30.5 cm, the thickness is 5.6 cm, and the span is 47 cm (roughly corresponding to the NACA 0018 profile). The airfoil is hollow and contains 30 pressure taps along the body, as shown in the right figure.** Using these pressure taps, you can collect the pressure data at each position and integrate them into lift and drag forces, from which the coefficients of lift and drag could be roughly determined.

Since the data collection procedure is similar to what we did in Lab3, you will be provided with the experimental data collected in the following procedure. **Here is how your AI collected the data:**

1. Write the MATLAB code to get the pressure data from 30 pressure transducers via Photon at the same time. The MATLAB files can be accessed [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab4/Code%26Data.zip) for direct download.

```MATLAB
%You will not use this script. Just to explain how to collect the data.
%Name of the photon inside the airfoil
name = 'MRSAIRFOIL'; 
%Access token
atoken = 'e9cf36b5a026caed895292f11d0d2cb7e201fd12'; 

g = Photon(name,atoken);

[pt,pb,aoa] = g.mrsairfoil; % This command collects the pressure data in pt (pressure top), pb (pressure bottom) and angle of attack (aoa) from a gyro sensor embedded in the airfoil. 
%In real experiments, there is actually a for-loop to execute this command multiple times.

```
2. Turn on the wind tunnel. Start at the minimum speed. Manually set the airfoil to be at aoa of 0 deg. (Unlike Lab3, no servos are installed and the aoa of the airfoil can only be adjusted manually.) 

3. Increase aoa monotonically, and take 5 measurements from photon each time the aoa is increased. There is a huge force sensor below suppporting the airfoil with two connecting rods, as can be seen in the airfoil figure. The force data (in gram), including drag (horizontal component) and lift (vertical one) are taken simultaneously with a Labview Program developed by Mike. Since the airfoil we are using is symmetric, only one side is measured, which is the one shown in Fig 2.1. 

4. After finishing all the measurements for that speed, manually change to another higher speed and repeat all the measurements twice.

5. Data format: you will be provided with two kinds of [data](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab4/Code%26Data.zip).

One is from MATLAB. The name indicates the speed (**Speed1: 4.5m/s, Speed2: 5.5 m/s, Speed3: 8.4 m/s**) and it contains [aoa from gyro sensor, pressure tap1, pressure tap2, ..., pressure tap30], 31 data in the column. Pressure taps 1 to 16 are on the top and 17-30 are on the bottom. 5 measurements are taken each time aoa is changed manually, but unfortunately, the aoa data from the gyro sensor always exhibit some uncertainty. **You should average the five measurements of aoa and pressure data before using them.** **Measured pressure is gauge pressure.** **You will only be required to use "speed1R.mat" for questions 2.6.**

The other one is from the huge force sensor. The folder name indicates the speed and the file name indicates the angle where the measurements are taken. The angle is input manually by reading the data from the gyro sensor. The force measurements and the pressure measurements above are taken simultaneously. So each txt file here corresponds to 5 measurements in the matrix above. **It is better to use the averaged aoa data in mat file for the angle of force data than use the angle contained in the txt filename. Please ignore the Velocity and Time columns (3rd and 4th columns) in the txt files.** **You will only be required to use the averaged lift and drag data for questions 2.5 and 2.8.** 

Units: aoa in deg, pressure in Pascals (Pa), and force in gram (g).

You can use the MATLAB program called [dataread_.m](https://github.com/PrincetonUniversity/MAE224-Spring2021/tree/main/Lab4/MATLAB_Scripts) to read these two kinds of data. Read the code to learn how to use the data. On MAC OS, you need to change the backslash to slash in line 9, 10 and 44 due to the difference in filepath from Windows.

### Matlab Code to help with Pressure Integration

We have a MATLAB function called `airfoil_normals.m`, which again, can be found [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab4/Code%26Data.zip). This function has the following format:

```MATLAB
[ xn, yn, u, v ] = airfoil_normals( aoa, plot_flag ); %plot_flag = 0 for not plotting.
```

`aoa` is the input aoa for the airfoil (from saved data). The function returns 4 vectors: `xn` and `yn` are the x and y locations of the pressure taps given from the leading edge of the airfoil and cylinder. `u` and `v` are the surface normals at those locations. If plot_flag is nonzero, the function also generates a plot of the body with the associated surface normals, note that flow is from left to right (as it should be). You will need the information about the surface normals in order to integrate the pressure distribution along the airfoil to resolve lift and drag. The function of the curve for the airfoil shape is also provided in the code of this function. It is a NACA0018 airfoil.

```MATLAB
%eqn to enerate NACA 0018 Points%
naca = @(x,t,c) 5.*t./100.*c.*( 0.2969.*sqrt(x./c) ...
                -0.1260.*(x./c) - 0.3516.*(x./c).^2 ...
                +0.2843.*(x./c).^3 - 0.1015.*(x./c).^4 );
xs=c.*[0:0.01:1];  % c is the chord length 
ys=naca(xs,18,c);  % 18 corresponds to 18% thickness in NACA0018. 
%plot(xs,ys); %that will generate the top surface of NACA0018
```

We also provide a MATLAB function called `airfoil_surface`. It will return an array, which contains the "1D surface area" of each pressure tap on the airfoil section. (unit: meter). For full surface area (unit of m^2) , you need to multiply the array by the airfoil span. 

```MATLAB
Sn = airfoil_surface(c)
%input: c, the chord length in meter
%output: Sn, the surface area for each pressure tap, corresponding to the order of pressure transducers. 
```

### Questions

1.1 Theoretically, what is the lift for our symmetric airfoil at zero aoa? Why?

1.2 Explain why the lift starts decreasing at a certain aoa. What is that angle called? How will drag change? Why is that? (Hint: take a look at P19 of the "Theory" Slides. )

1.3 Why is the pressure coefficient never higher than 1 (although it can be much lower than -1) theoretically? (hint: think about Bernoulli's equation)

1.4 The wings of aircraft are usually designed in such a way that the pressure difference between top and bottom surfaces generates an upward lift force. If the aircraft is flipped over, then the lift force will become downward, causing the plane to fall. So, why are stunt planes capable of flying upside down?

1.5 **Bonus(5%):** In some research, people are interested in the motion of [droplets](https://journals.aps.org/prfluids/abstract/10.1103/PhysRevFluids.5.122501) or bubbles, like how the aerosol transport spreads virus in covid-19 research. One easy way to do this is to model the droplets or bubbles as spheres in a flow field, and do a force analysis. One component would be the drag force. For laminar flow, can you write the formulae explicitly for the drag coefficient and the drag force in terms of sphere diameter d, flow dynamic viscosity μ and flow density ρ_l? Dont just use D for drag, like the C_d formula above. Write explicitly. If the sphere density is ρ_s, what would be the acceleration due to drag? Can you explain roughly how to derive the expressions? Hint: In Lab3, we did a dimensional analysis for the relation betweeen these parameters. For an explicit expression, you may refer to Stoke's law. 

2.1 Calculate the Reynold's number for each speed, taking air density to be 1.2 kg/m^3, air dynamic viscosity to be 1.8e-5 Pa*s and the characteristic length to be the chord length. (Speed1: 4.5m/s, Speed2: 5.5 m/s, Speed3: 8.4 m/s) 

**For the following questions, you should first average the five measurements in the mat files (the variable "presraw" in dataread_.m) before using them to plot.**

2.2 For speed3, choose 3 angles that spans the dataset. Calculate the pressure coefficient at each point and plot its distribution profile for each angle against the position along the chord length (x/c). (Hint: Find the projections of these pressure tap points on the chord by using the airfoil_normals with aoa = 0. Refer to the figure on "Theory" Slides P6.) Does C_p exceed 1 at some positions? Why is that? (hint: what will happen to Cp if the assumptions for Bernoulli's equation are not valid? You can also explain from other aspects.) 

2.3 To find the lift and drag coefficients, you will need to know the forces on the body. If the influence of the developed boundary layer, i.e. the viscous effects, on the airfoil is not strong, can you think of a way to determine the forces based on the pressures measured from the pressure taps? Remember, F = P*A, you cannot directly sum up the pressure as the force! Hint1: refer to the last problem in Lab0 worksheet. Hint2: Use the MATLAB functions airfoil_normals and airfoil_surface. 

For each speed (Speed 1-3), calculate the section lift and drag coefficients from the pressure taps and plot them against aoa. Plot these 6 curves in two figures (lift and drag) with measured scattered points. Include the error bars for aoa and these coefficients from averaging 5 measurements at each angle. Explain how you calculate C_l and C_d from the pressure taps. From your plot, determine the critical aoa. Briefly explain the trends you see in terms of the relative magnitude and effect of Reynolds number.

2.4 For speed2, find the critical aoa by C_l and C_d calculated from 2.3. Plot the pressure distribution on the top of the airfoil at an angle right before stall and another angle right after stall. Compare them and explain the differences. 

2.5 For each speed, using the data from the force sensor, plot the section lift and drag coefficients against aoa. Choose one speed to compare the computed coefficients from the force sensor and pressure taps. Are they exactly measuring the same thing? What accounts for the differences?

2.6 "speed1R.mat" is collected in the same way as "speed1.mat" except that the measurements are performed starting from 30 deg to 0 deg. ("speed1.mat" and other data are measured from 0 deg to ~40 deg, see the steps 2 and 3 above). Plot the section lift and drag coefficients against aoa, and compare with the plots of "speed1.mat". Maybe it is better to plot each coefficient in one figure, showing the comparison between "speed1.mat" and "speed1R.mat". Briefly state the difference. 

2.7 Theory tells us that the lift curve is almost linear in the attached region. For speed 3, fit a line to the data points in the attached flow region (small aoa). Plot this line along with your lift curve. What is the slope? Is it different from theoretical predictions? The theoretical prediction is 2*pi when angle is expressed in rad. 

2.8 **Bonus(10%)**: Force data for another speed, "speed4" are provided in one txt file. During the measurements, aoa of the airfoil is increased manually and monotonically from 0 to ~40 deg. The changing speed is not uniform. So the time cannot give you any useful information. Can you provide a reasonable guess of the wind speed based on the data analysis above? Can you also provide a way to infer the critical aoa? 

## QBlade Simulation
Using the QBlade software, simulate the airfoil used in this lab. You can find the description in the experiment session above. If you could not download and use the QBlade software, you may access it through apporto here: https://princeton.apporto.com/ by logging in using your netID and password, then launching the Q-Blade app. **Please use MATLAB to plot the data exported from QBlade (i.e. txt files).** It is better to make a MATLAB program to read data from txt files and then plot them since we will compare the simulation and experimental results. _Discuss each of the results in this section. Compare parts 1-3 with the experimental data_. **Follow the instructions below.**

1. 	Plot C_L and C_D versus alpha for the three different Reynold's numbers in the experiments and compare it with the experimental data in the same plots. (Please refer to questions 2.1 for three Reynold's numbers we will use in the experiment.) In addition, make a C_P plot for 0 degrees and the critical angle for v = 8.4 m/s (speed3)
2.	Determine the critical angle for each Reynold's number and plot this as a function of Reynold's number.
3.	Make a figure plotting C_L as a function of Reynold’s numbers for alpha = 0 degrees, 5 degrees, critical angle.

For the following two parts, please choose one of the three Reynold's numbers. 

4.	Now vary the thickness using the NACA 0018 profile as the starting point. For three thicknesses, plot C_L and C_D versus alpha.
5.	Vary the max camber ratio using the NACA 0018 profile as the starting point. For three ratios, plot C_L and C_D versus alpha. (You also need to change the position of max camber instead of 0 here.)

For the instructions on QBlade, please refer to this [page](https://github.com/d008/MAE224/wiki/Introduction-to-Airfoils-and-Qblade). Please also ignore all the questions and "Lab4 Manual" on that page. You can also seek assistance from the official guidelines. There are variable lists at the end of Chapter 6 and Chapter 7 in the official guideline, in case you are confused with or interested in some variables in QBlade.

## Lab Write-Up  
You can use the same plots within the same group, but work on your own texts for the individual parts.

### Abstract (5%)   
- A short paragraph summarizing your work, including the task and the results.   

### Introduction (15%)  
- Clearly state lab objective.(5%)
- Conceptual questions (1.1-1.4,2.1 in Questions section) (10% for 1.1-1.4,2.1)

### Experimental Results (30%)
- Plots in Questions 2.2, 2.3, 2.4, 2.5, 2.6 and 2.7. You should include one brief sentence to explain what each plot is, or put a title on those plots. **If you are asked to explain how to plot the figures in those Questions, please include the plot procedure in the group part.**

### QBlade Simulation (20%) (done individually)
- Follow the instructions
- Include all plots and discussion of your observations

### Discussion (20% + 15%) (done individually)
- Questions 1.5 (5% bonus), 2.1 to 2.7, 2.8 (10% bonus) 

### Conclusion (10%) (done individually) 
- Summarize your **findings** (don’t just state what you did!).  