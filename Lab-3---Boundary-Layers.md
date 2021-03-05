Today, we explore the **velocity profile** in a **channel flow** (ie, how the velocity changes as a function of the distance from the channel wall). You will do this by measuring the velocity along the cross section of the channel using a **pitot tube**. An actuator (**servo**) connected to the pitot tube allows it to be moved up and down with commands from the Photon. A **pressure transducer** connected to the pitot tube will record the difference in pressure between the total pressure and the static pressure.

In measuring the velocity profile in the flow, you should see the presence of a **boundary layer**, which changes in thickness with the position in the tunnel (*x*) and the flow speed (*U*).

## Recap of boundary layers

In order to satisfy the no-slip condition at solid boundaries in flows at high Reynolds numbers, a thin boundary layer forms in which the velocity changes from 0 at the wall to the free-stream value U at some distance away. The boundary layer thickness ![](https://github.com/d008/MAE224/blob/master/equations/delta.png) is typically defined as the distance from the wall at which the velocity reaches 99% of the free-stream value, U. For laminar flow over a flat plate, one can show that the boundary layer thickness ![](https://github.com/d008/MAE224/blob/master/equations/delta.png) grows as ![](https://github.com/d008/MAE224/blob/master/equations/sqrtx.png). Use dimensional analysis together with the fact that ![](https://github.com/d008/MAE224/blob/master/equations/deltasimx.png) to figure out the functional form for ![](https://github.com/d008/MAE224/blob/master/equations/delta.png). That is, consider the dimensions of the other important variables (U and ![](https://github.com/d008/MAE224/blob/master/equations/nu.png)) to see how they can fit together with ![](https://github.com/d008/MAE224/blob/master/equations/sqrtx.png) to form a length scale. This will be correct up to a numerical prefactor, which turns out to be about 4.91.

Boundary layers were covered in the Monday lab lecture, and you'll study them in greater depth in the fluids lecture course. A quick recap: when a fluid is flowing over a solid surface (such as an airplane wing or, in this lab, the bottom surface of a wind tunnel), **friction** causes the air directly on top of the surface to "stick" to the surface, and its velocity is 0. **The boundary layer is the region of the flow above this surface in which the velocity goes from 0** (directly above the surface) **to the nearly-constant velocity well above the surface** (we'll define it to be the point at which the velocity is 99% of the free-stream velocity). The **thickness of the boundary layer ![](https://github.com/d008/MAE224/blob/master/equations/delta.png) grows** along the direction of the flow (it increase with *x*), as is sketched in the image below.

<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/BL1.png" width="600">  
</p>  

Before you go on, talk with your group and make sure you understand what the solid thick line, arrows, and curved dashed line correspond to in the figure above!

One canonical fluid dynamics problem is the **laminar boundary layer growing over a flat plate**. When a flat plate is introduced to a uniform, laminar flow parallel to the plate surface, as sketched above, the thickness of the boundary layer grows as ![](https://github.com/d008/MAE224/blob/master/equations/deltasimx.png), which means the thickness is proportional to the square root of the position along the plate.

Boundary layers eventually become **turbulent** far enough down a plate, typically starting the transition around Re_x = 10^5 and becoming fully turbulent by Re_x = 3x10^6, where Re_x is the Reynolds number based on distance x.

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

At the start of your Matlab script, set up the connection to the Photon with the following code:
```matlab
photon_name =  'my_photon'; % YOUR PHOTON ID OR NAME HERE
access_token = 'abc123'; % YOUR ACCESS TOKEN HERE

%Instantiates a new Photon object
g = Photon(photon_name,access_token);
g.getConnectedDevices();
```

Now, `g` is an instance of the `Photon` class, which you will use to interact with the Photon device in the lab. To tell Matlab that a servo is attached to pin `D0`, use the following code:
```matlab
g.attachServo('D0');
```

To move the servo, use the following code:
```matlab
if g.getConnection()
    current_position_ticks = g.move(servo_position_ticks);
end
```

This will move the servo to the position set by your variable `servo_position_ticks`, which is a number ranging from approximately 60 to 115. Note that in the code above, the `.move()` method is used only if Matlab is able to connect to the Photon (that is, if `g.getConnection()` returns True).

## Calibrating the servo movements

Now, we can make the servo move to some position set by a "tick" value, but we do not yet know what *physical* position this corresponds to. For our lab, we want to report the velocity in the boundary layer as a function of the distance above the channel surface, not as a function of the number of ticks we've made the servo move (which has no physical relevance).

So, we must calibrate the servo position; in other words, we must find out **what the change in position of the servo is (in millimeters, for example) per the change in "ticks" we set in Matlab**. Talk with your group and try to figure out how you can determine this quantity (millimeters/tick) for your group's servo. Your AI has a ruler in the lab that they can help make measurements with. In your lab report, you should include what the (millimeters/tick) value is for your servo, explain what procedure you used to determine it, and show a figure that presents your calibration data and the way you got the calibration from the data.

As a hint, think about how you can use the [`polyfit`](https://www.mathworks.com/help/matlab/ref/polyfit.html) function in Matlab for this step of the lab.

## Finding the lowest position of the servo

Now that you know how many millimeters the servo moves when you change the tick position by a given amount, the final step in calibrating it is to find the tick position that just barely brings the pitot tube to the bottom surface of the channel. Ask your AI to install the servo/pitot tube in the wind tunnel, and work with them to find the tick position at which the probe is just barely touching the surface.

Once you've done this, work with your group members to write out a linear equation that tells you the (position of the pitot probe above the surface) as a function of the (tick position you set the servo to in Matlab). To be super accurate, we want to know the position of the *center* of the pitot probe, which has an outer diameter of 2 mm, above the surface.

# Velocity measurements with the pressure transducer

In this lab, you will have to draw on your knowledge of pitot tubes from Lab 2 to calculate the velocity, given a pressure difference you measure with a pitot tube. Your AI has wired a Honeywell x pressure transducer to your Particle Photon, and connected the two probes from the pitot sensor to the transducer's two ports. With your group, use the data sheet for pressure transducer provided below to relate the voltage difference that the transducer measures to the corresponding velocity.

<p align="center">
<img src="https://github.com/d008/MAE224/blob/master/Lab%20Equipment%20and%20Etc/HSCDRRN001NDAA3%20Lab%203%20Low%20Range%20Pitot%20Tube%20Sensor.png" width="600">  
</p> 

The output of the pressure transducer is wired to the analog pin `A0` on your Photon. Work with your group members to write a script that continuously prints (a) the voltage measured by the transducer, using `g.AnalogRead(read_pin)`, (b) the corresponding pressure, using the calibration equation above, and (c) the corresponding velocity, using the Bernoulli equation. When you have this working, ask your AI to blow into the end of the probe, and see if you're calculating a reasonable velocity (what were the typical velocities you measured by blowing into the pitot probe connected to a manometer in Lab 2?).

# Running the experiment

Now that you've gotten used to controlling the servo and making measurements with the pressure transducer, it's time to write the code you'll use to run the experiment. The lab will involve determining **six total velocity profiles**, each obtained by making velocity measurements at different heights above the channel surface. You will do this at **two positions along the channel**, and with **three wind tunnel air speeds**, for a total of six velocity profiles.

Moreover, for every position at which you're making a velocity measurement, you'll want to make ~20 measurements, for two reasons. First, having many measurements to average will reduce the experimental error associated with each datapoint you report. Second, we do not know if the boundary layer will be laminar or turbulent--if it is turbulent, there will be *natural* fluctuations in the velocity (that may appear to be error at first glance!) that we need to average out in order to obtain the *average* velocity profile.

This may sound incredibly tedious. Luckily, we can make use of loops in Matlab to drastically reduce the amount of manual input we need to provide to the software as we're collecting data. Work with your group to write a Matlab script that can be run once per velocity profile you're obtaining (so you'll run it six times). You'll want to have **finer resolution near the surface** (measuring the velocity at every tick position for the first 20 ticks, say), but after that, you can have coarser resolution (skipping every other position, for example) to save time. Before entering the loop that moves the servo position, define a `vector` that stores the tick positions you want to take measurements at, so you can loop with something like `for tick_position = tick_positions_to_test`.

Here is a suggestion for the structure of your loops:

```matlab
% pre-allocate the array that stores all your data

for ... % each position you want to move to
   
   % move the servo to this position
   % wait a few seconds for the velocity profile to stabilize
   
   for ... % the 20 measurements you want to make at each position

      % record the pressure
      % wait ~ half a second

   end

   % save all your data to a file, in case the code crashes and you need to restart
end
```

If you're making *n* pressure measurements at *m* locations each, a good option for storing your data would be to put it into an [array](https://www.mathworks.com/help/matlab/matrices-and-arrays.html), in which the rows each correspond to one position of the transducer, and the columns correspond to the 20 measurements you make at each position. You'll also want to record the position of the servo at each row. Refer to the portion of the [Matlab tutorial](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab0/MATLAB_Tutorial.m) on saving and loading data, and make your script save data (to a well-organized directory on your computer!) periodically, so if your code crashes or the connection is lost mid-experiment, you don't need to re-start from scratch.

You're setting the position of the servo with a "tick", which you can convert to a height (with your calibration), and you're recording voltages from the pressure transducer, which you'll convert to velocities. A question comes up: **should you save your data in these "raw" units (ticks and voltages), or convert them right away to the quantities that are relevant for this lab (heights and velocities) and save those?** Consider what would happen if, next week when you're making figures for your lab report, you realized you might have forgotten the 2 in the Bernoulli equation when converting the pressure to the velocity, or you might have used the calibration equation for the wrong pressure transducer, but you no longer have the Matlab file that you used to take the data to refer to. If you saved the velocities, but not the voltages, you'd be out of luck. Since the conversion from the "raw" units to the "physically-relevant" ones is computationally very fast in this case (you're just evaluating some algebraic equations), to avoid scenarios like this, **it's recommended that you store data in the "raw" units (tick positions, voltages), and then convert to the physically-relevant ones in the scripts you use to analyze your data**.

# Analyzing your results for the report: how do the boundary layers behave?

## Lab Write-Up  

Your report is expected to include:  
### Abstract (10%)  
- A short paragraph summarizing your work, including the task and the results.   

### Introduction (15%)
- Clearly state lab objective.  
- Physics of boundary layers.  
o	Why do they exist?  
o	What do you expect the boundary layer to look like in the channel?

### Experimental procedure (10%) 
- Calibration of the servo motor.
- Explain why and how you made each of your measurements, and explain the data processing you employed to arrive at your final results.

### Results (15%) 
- Show one figure of the velocities in all six measured boundary layers (with vertical position on the vertical axis, and velocity on the horizontal axis. Include error bars corresponding to the standard deviation of the measured velocities.
- As a separate plot, show the boundary layer thickness as a function of position for the three different free-stream velocities.

### Discussion (35%) (**done individually**)
- **Explain** if your results were what you expected- don't just state what trends you saw. Why did these observed trends occur? 
- Compare the boundary layer growth to the growth of a laminar boundary layer over a flat plate. How similar are they? Discuss some reasons that they might differ. [??? Maybe they can rescale their results to dimensionless units, and compare them against the Blasius solution we give them. They can also compare the growth of the boundary layer (delta vs x) to the power-law relations for laminar and turbulent boundary layers?]
- Calculate, for a flat plate boundary layer that is initially laminar, at what *x* position you'd expect it to become turbulent. Where is this in relation to the locations at which you made measurements?
- Comment on the standard deviation of the velocities you measure. What sets how big these are?
- What other techniques could someone have employed to measure the velocity in a similar flow? 
- Follow the [Error Analysis Guidelines from Lab 2](https://github.com/d008/MAE224/wiki/Lab-2:-Pipe-Flow#error-analysis-guidelines) to perform a similar error analysis in which you propagate uncertainty in your measurements--the reported accuracy of the pressure transducer--to uncertainties in your velocities. Comment on the differences between this source of uncertainty and the variability in velocities you measure at a single location/flow rate. [???]

### Conclusions (15%)  (**done individually**)
- Summarize your **findings** (don’t just state what you did!).  