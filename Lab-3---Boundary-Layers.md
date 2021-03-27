Today, we explore the **velocity profile** in a **channel flow** (ie, how the velocity changes as a function of the distance from the channel wall), which exhibits **boundary layers**. You will do this by measuring the velocity along the cross section of the channel using a **pitot tube**. An actuator (**servo**) connected to the pitot tube allows it to be moved up and down (in the *y* direction) with commands from the Photon. A **pressure transducer** connected to the pitot tube will record the difference in pressure between the total pressure and the static pressure.

In measuring the velocity profile in the flow, you should see the presence of a **boundary layer**, which changes in thickness *δ* with the position in the tunnel (*x*) and the flow speed (*U*). We will see how the boundary layer changes with **flow speed** (making measurements with the wind tunnel at three different speeds) and **position** (making measurements at two positions along the wind tunnel).

## Viewing the Photons and servos remotely

A camera in the lab is set up to observe the servos, so you can see when you've gotten your servo to move. One person from each group should get the **IP address**, **username**, and **password** from your AI, and then navigate to the IP address in Chrome. Download the plugin and launch the app, then re-enter the IP address, username, and password. *Please do not control the camera from the app!*


## Recap of boundary layers

Boundary layers were covered in the Monday lab lecture, and you'll study them in greater depth in the fluids lecture course. A quick recap: when a fluid is flowing over a solid surface (such as an airplane wing or, in this lab, the bottom surface of a wind tunnel), **friction** causes the fluid directly on top of the surface to "stick" to the surface, and its velocity is 0. **The boundary layer is the region of the flow above this surface in which the velocity goes from 0** (directly above the surface) **to the nearly-constant velocity well above the surface** (we'll define it to be the point at which the velocity is 99% of the free-stream velocity). The **thickness of the boundary layer ![](https://github.com/d008/MAE224/blob/master/equations/delta.png) grows** along the direction of the flow (it increases with *x*), as is sketched in the image below.

<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/BL1.png" width="600">  
</p>  

Before you go on, talk with your group and make sure you understand what the solid thick line, arrows, and curved dashed line correspond to in the figure above!

One canonical fluid dynamics problem is the **laminar boundary layer growing over a flat plate**. When a flat plate is introduced to a uniform, laminar flow parallel to the plate surface, as sketched above, the thickness of the boundary layer grows as ![](https://github.com/d008/MAE224/blob/master/equations/deltasimx.png), which means the thickness is proportional to the square root of the position along the plate. More specifically, the dimensionless laminar boundary layer height is equal to a constant value times the inverse of the square root of the Reynolds number of the position along the plate (*Re_x*). The **Reynolds number** describes the ratio between the inertial forces and viscous forces in the flow; turbulence tends to occur when the Reynolds number is very large, meaning the viscous forces are much smaller than the inertial forces. The **Blasius solution** for the velocity field within a laminar boundary layer yields the velocity as a function of the position along the plate (*x*) and the position above the plate (*y*). This solution is obtained **numerically**, yielding a **dimensionless velocity** (the velocity *u* divided by the free-stream velocity) as a function of a **single dimensionless "independent" parameter** *η* that combines *x* and *y*, according to the definitions below. The numerical solution is available [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab3/blasius_solution_laminar_boundary_layer.csv).

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/blasius_variables.PNG" width="300">  
</p>  

Here, *ν* is the kinematic viscosity of the fluid.

Boundary layers eventually become **turbulent** far enough down a plate, when the Reynolds number *Re_x* has grown to a large enough value. This transition is sketched in the figure below.

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/BL_transition_schematic_CengelCimbala.PNG" width="700">  
</p>  

*(From Fluid Mechanics: Fundamentals and Applications by Cengel and Cimbala)*

This transition to turbulence tends to occur when *Re_x* is around 10^5. The equations below give the definition of the Reynolds number and the equations for the boundary layer height in the laminar and turbulent cases.

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/bl_height_equations.PNG" width="500">  
</p> 
 
# Calibrating the servo, which moves the pitot probe

Measuring the boundary layer profile involves finding the velocity of the flow over a range of positions above the surface. To do this, you will move a pitot tube linearly using a servo (connected to a Particle Photon).

## Setting up Matlab to communicate with the Photon

As in Thermo last semester, you'll control the Particle Photon using Matlab. To get this set up, add the file [`photon.m`](https://github.com/d008/MAE224/blob/master/Source%20Files/MATLAB%20v1/Photon.m), which defines the `Photon` class with which we interact with the Particle Photon, to your Matlab path. **This is a different file than the `photon.m` that was used in Thermo last semester, so make sure you're using the right one!** It may be easiest to delete the file from last year, so there's no confusion.

Your AI will give you the photon name and access token which you can use to communicate with your group's Photon.

## Controlling a servo with Matlab

Your AI has wired a servo to your group's Photon. The table and schematic below show that there are three connections involved: one provides power to the servo, one grounds it, and one takes the digital signal from the Photon to control the position.

**Wire Color** | Electrical | Pin   
 --- | --- | ---   
 Red | +5V | VIN   
 Black | Ground | GND 
White | Signal | SIG  

<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/example2circuit.png" width="600">  
</p>   

Create one Matlab script (called `move_servo.m`, say), that you'll be able to use to move the servo throughout the course of this lab. At the start of your Matlab script, set up the connection to the Photon with the following code:
```matlab
photon_name =  'my_photon'; % YOUR PHOTON ID OR NAME HERE
access_token = 'abc123'; % YOUR ACCESS TOKEN HERE

%Instantiates a new Photon object
g = Photon(photon_name,access_token);
```

Now, `g` is an instance of the `Photon` class, which you will use to interact with the Photon device in the lab. To tell Matlab that a servo is attached to pin `D0`, use the following code:
```matlab
g.attachServo('D0');
```

To move the servo, use the following code:
```matlab
g.move(servo_position_ticks);
```

This will move the servo to the position set by your variable `servo_position_ticks`, which is a number ranging from approximately 60 to 115. 

## Calibrating the servo movements

Now, we can make the servo move to some position set by a "tick" value, but we do not yet know what *physical* position this corresponds to. For our lab, we want to report the velocity in the boundary layer as a function of the distance above the channel surface *y*, not as a function of the number of ticks we've made the servo move (which has no physical relevance).

So, we must calibrate the servo position; in other words, we must find out **what the change in position of the servo is (in millimeters, for example) per the change in "ticks" we set in Matlab**. Talk with your group and try to figure out how you can determine this quantity (millimeters/tick) for your group's servo. Your AI has a ruler in the lab that they can help make measurements with. In your lab report, you should include what the (millimeters/tick) value is for your servo, explain what procedure you used to determine it, and show a figure that presents your calibration data and the way you got the calibration from the data.

As a hint, think about how you can use the [`polyfit`](https://www.mathworks.com/help/matlab/ref/polyfit.html) function in Matlab for this step of the lab. Create a new Matlab script that takes your experimental data obtains the (millimeters/tick) calibration and creates the figure for the lab report.

## Finding the lowest position of the servo

Now that you know how many millimeters the servo moves when you change the tick position by a given amount, the final step in calibrating it is to find the tick position that just barely brings the pitot tube to the bottom surface of the channel. Ask your AI to install the servo/pitot tube in the wind tunnel, and work with them to find the tick position at which the probe is just barely touching the surface. *(With your `move_servo.m` file, start at around tick position 110 and move the servo downwards (increasing the tick) until it barely touches the bottom surface. Be careful not to extend it too far, since the end of the pitot tube can become bent.)* 

Once you've done this, work with your group members to write out a linear equation that tells you the (position of the pitot probe above the surface) as a function of the (tick position you set the servo to in Matlab). To be especially accurate, we want to know the position of the *center* of the pitot probe, which has an outer diameter of 2 mm, above the surface. Write down this equation, which you'll use in analyzing your data next week.

# Velocity measurements with the pressure transducer

In this lab, you will have to draw on your knowledge of pitot tubes from Lab 2 to calculate the velocity, given a pressure difference you measure with a pitot tube. Your AI has wired a Honeywell pressure transducer to your Particle Photon, and connected the two probes (total pressure and static pressure) from the pitot sensor to the transducer's two ports. With your group, use the data sheet for pressure transducer provided below to relate the voltage difference that the transducer measures to the corresponding velocity. (With the Photon, the voltage supplied **V+ is 3.337 V**.)

<p align="center">
<img src="https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/images/HSCDRRN001NDAA3%20Lab%203%20Low%20Range%20Pitot%20Tube%20Sensor_noVPlus.png" width="600">  
</p> 

The output of the pressure transducer is wired to the analog pin `A0` on your Photon. Work with your group members to write a new Matab script (called `print_data_continuously.m`, say) that continuously prints (a) the voltage measured by the transducer, using `g.analogRead(read_pin)`, (b) the corresponding pressure, using the calibration equation above, and (c) the corresponding velocity, using the Bernoulli equation. When you have this working, ask your AI to install the pitot probe in the wind tunnel and turn it on, and see if you're calculating a reasonable velocity. Try moving the pitot probe to a new position with `move_servo.m` and see if the velocity changes as you expect it to!

# Running the experiment

Now that you've gotten used to controlling the servo and making measurements with the pressure transducer, it's time to write the code you'll use to run the experiment. The lab will involve determining **six total velocity profiles**, each obtained by making velocity measurements at different heights (*y* values) above the channel surface. You will do this at **two positions along the channel** (two *x* values), and with **three wind tunnel air speeds**, for a total of six velocity profiles. The measurements will be done at *x* = 0.494 m (the "closer" position) and *x* = 1.495 m (the "farther" position) along the wind tunnel.

Moreover, for every *y* position at which you're making a velocity measurement, you'll want to make ~20 measurements, for two reasons. First, having many measurements to average will reduce the experimental error associated with each datapoint you report. Second, we do not know if the boundary layer will be laminar or turbulent--if it is turbulent, there will be *natural* fluctuations in the velocity (that may appear to be error at first glance!) that we need to average out in order to obtain the *average* velocity profile.

This may sound incredibly tedious. Luckily, we can make use of loops in Matlab to drastically reduce the amount of manual input we need to provide to the software as we're collecting data. The code below serves as a template for the script you can use to take data. **Work with your group to fill in code marked with the ellipses (...) to create a script that you can run once per velocity profile.**

```matlab
clear
clc

% define the name for this case
data_file_name = 'file_name_for_this_condition.mat';

% Connect to the Photon
photon_name =  'your_photons_name';
atoken = 'access_token';
g = Photon(photon_name,atoken);
g.attachServo('D0');

% Define the tick positions to test, a vector called
% "tick_positions_to_test". Measure every position for the first 20 positions 
% above the surface, then every other position until you get to halfway up the
% channel height (the total height is 78 mm).
% ...

% Create a 2D array called "voltages" to store the recorded voltages in. The 
% rows should correspond to the different tick positions to test; the 
% columns should correspond to each of the ~20 measurements you make at
% each position.
% ...

% only change these few lines if you're re-starting measurements after the
% code crashed part-way through the data acquisition
starting_tick_i = 1;
if false
    load(data_file_name); % load the tick positions and voltages as previously saved
    starting_tick_i = 15; % change to whatever row in "voltages" you want to start with
end

% Loop through each position 
for % ... something involving the tick positions to test
    
    % ... move the servo to the correct position, wait a few seconds
    
    % loop through the multiple measurements made at this tick position
    for % ... something involving the number of measurements at each position
        
        % ... read the voltage, store it in the correct spot in the
        % "voltages" matrix

        % wait half a second
        
        % if you want, you can also have it calculate and print the 
        % velocity corresponding to the voltage that was just read
        
    end
    
    % save the tick_positions_to_test vector and the voltages array to a
    % file
    save(data_file_name,'tick_positions_to_test','voltages');
    
end
```

Your code will save two variables, the 1-D vector `tick_positions_to_test` and the 2-D array `voltages`, into a single `.mat` file, which you can load later on to make your plots. Note that what's being saved is the "raw" data, as opposed to the calculated heights (in place of the tick positions) and the calculated velocities (in place of the voltages).

To understand why we do this, consider what would happen if, next week when you're making figures for your lab report, you realized you might have forgotten the 2 in the Bernoulli equation when converting the pressure to the velocity, or you might have used the calibration equation for the wrong pressure transducer, but you no longer have the Matlab file that you used to take the data to refer to. If you saved the velocities, but not the voltages, you'd be out of luck. Since the conversion from the "raw" units to the "physically-relevant" ones is computationally very fast in this case (you're just evaluating some algebraic equations), to avoid scenarios like this, **it's recommended that you store data in the "raw" units (tick positions, voltages), and then convert to the physically-relevant ones in the scripts you use to analyze your data**.

# Lab Write-Up  

You can download experimental data that has been obtained by the AIs [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/tree/main/Lab3/experimental_data). There is one `.mat` file for each velocity profile, which contains two variables: `tick_positions_to_test` and `voltages`. The *i*-th row of `voltages` gives the 20 measurements taken at the tick position in the *i*-th entry of `tick_positions_to_test`. To convert the tick positions to a physical height above the boundary layer surface (the *y* value), use a calibration of 1.0 mm/tick, and a lowest tick position of 118. You can use all six provided datasets for your report.

Your report is expected to include:  
### Abstract (5%)  
- A short paragraph summarizing your work, including the task and the results.   

### Introduction (20%)
- Clearly state lab objective.  
- Physics of boundary layers.  
o	Why do they exist?  
o	For parallel flow over a flat plate, how do boundary layers grow in height with *x*, when they are laminar and when they are turbulent? What are qualitative differences between laminar and turbulent flow?

### Experimental procedure (15%) 
- Calibration of the servo motor (including the figure discussed earlier).
- Explain why and how you made each of your measurements, and explain the data processing you employed to arrive at your final results. Among other things, this should include a derivation of the equation used to calculate velocity given pressure, starting with the Bernoulli equation. Make sure to state how you determined the free-stream velocity and the boundary layer thickness *δ* for each of the profiles. (These can be eyeballed, or obtained more rigorously with Matlab for +1 extra credit for the free-stream velocity and +2 extra credit for the boundary layer thickness.)

### Results (25%) 
- Show one figure of the **velocities in all six measured boundary layers** (with vertical position on the vertical axis, and velocity on the horizontal axis). Include error bars corresponding to the standard deviation of the measured velocities at each point.
- In a separate figure, show the **boundary layer thickness** *δ* as a function of position *x* for the three different free-stream velocities.

### Discussion (25%) (**done individually**)
- **Non-dimensionalize** your velocity profiles to do a comparison with the **Blasius solution** for the profile of a laminar boundary layer over a flat plate, which is provided from a numerical solution [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab3/blasius_solution_laminar_boundary_layer.csv). (The first column is *η*, and the second column is *u* divided by the free-stream velocity.) The *x*-axis of your plot should be the non-dimensional velocity, and the *y*-axis should be *η*, calculated with the definitions given at the [top of this page](https://github.com/PrincetonUniversity/MAE224-Spring2021/wiki/Lab-3---Boundary-Layers/_edit#recap-of-boundary-layers). How does the experimental data compare to the Blasius solution, and why do they differ?
- Along with comparing the boundary layer profiles at certain positions to the laminar solution, we can compare the measured *growth* of the boundary layer thickness *δ* with *x* to the accepted results. With a new plot of the boundary layer thickness *δ* vs position *x* for the lowest free-stream velocity, **compare the experimental boundary layer height to the theoretical growth of a laminar boundary layer and a turbulent boundary layer** (ie, your plot should have one experimental curve and two theoretical curves). How similar are they? Discuss some reasons that they might differ (*hint: think how the experimental setup differs from the assumed conditions on which the theoretical results are based!*).
- In the previous two points, you probably found that the experimental results aren't congruent with a laminar boundary layer over a flat plate. Calculate, for a flat plate boundary layer that is initially laminar, at what *x* position you'd expect it to begin to **transition** to turbulence (with the free-stream velocities you measure). Where is this in relation to the locations at which you made measurements?
- Thinking back to the lecture for Lab 2, what **other techniques** could someone have employed to measure the velocity in a similar flow? What would be their pros/cons relative to the pitot tube measurements we used?
- **Extra credit:** Follow the [Error Analysis Guidelines](https://github.com/d008/MAE224/wiki/Technical-Report-Guidelines#error-analysis) to perform an error analysis in which you **propagate uncertainty in your measurements--the reported accuracy of the pressure transducer--to uncertainties in your velocities**. Comment on the differences between this source of uncertainty and the variability in velocities you measure. *(You can do this by either taking a single, characteristic value for the pressure, and calculate the associated uncertainty, or by taking a more involved approach and calculating the uncertainty for each of the points you measure. The second approach will be worth more extra credit than the first!)*

### Conclusions (10%)  (**done individually**)
- Summarize your **findings** (don’t just state what you did!). 

Make sure each figure has a descriptive caption, and is referenced and discussed in the text in the section in which it appears! **The group submission should be a maximum of five pages, and the individual submission should be a maximum of two pages.**