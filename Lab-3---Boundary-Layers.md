Today, we explore the velocity profile of a shear layer in a channel flow. You will do this by measuring the velocity along the cross section of the channel using a pitot tube. Pitot tubes can be used, with the help of Bernoulli’s equation, to measure the velocity at a point in the flow.  Actuators connected to the pitot tubes allow the pitot tubes to be moved up and down with commands from the Photon. You will again be using pressure transducers to measure pressure differences. 

The objective is to measure the boundary layer thickness as a function of wind tunnel speed and position. To do this, you will first obtain plots of velocity vs. distance from the wall in the channel. The boundary layer should be clearly visible!

## Quick intro to boundary layers

Boundary layers will be covered in greater detail in the lab lecture next week. When a fluid is flowing over a solid surface (such as an airplane wing or, in this lab, the bottom surface of a wind tunnel), friction causes the air directly on top of the surface to "stick" to the surface, and its velocity is 0. The boundary layer is the region of the flow above this surface in which the velocity goes from 0 (directly above the surface) to the nearly-constant velocity well above the surface. As we'll learn next week, the boundary layer gets thicker and thicker along the direction of the flow, as is sketched in the image below.

<p align="center">
<img src="https://github.com/mkfu/MAE224/blob/master/images/BL1.png" width="600">  
</p>  


# Calibrating the servo, which moves the pitot probe

Measuring the boundary layer profile involves finding the velocity of the flow over a range of positions above the surface. To do this, you will move a pitot tube linearly using a servo (connected to a Particle Photon).

## Setting up Matlab to communicate with the Photon

As in Thermo last semester, you'll control the Particle Photon using Matlab. To get this set up, add the file [`photon.m`](https://github.com/d008/MAE224/blob/master/Source%20Files/MATLAB%20v1/Photon.m), which defines the `Photon` class with which we interact with the Particle Photon, to your Matlab path. **This is a different file than the `photon.m` that was used in thermo, so make sure you're using the right one!** It may be easiest to delete the file from last year, so there's no confusion.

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

This will move the servo to the position set by your variable `servo_position_ticks`, which is a number ranging from approximately 50 to 120. Note that in the code above, the `.move()` method is used only if Matlab is able to connect to the Photon (that is, if `g.getConnection()` returns True).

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

The output of the pressure transducer is wired to the analog pin `A0` on your Photon. Work with your group members to write a script that continuously prints (a) the voltage measured by the transducer, (b) the corresponding pressure, using the calibration equation above, and (c) the corresponding velocity, using the Bernoulli equation. When you have this working, ask your AI to blow into the end of the probe, and see if you're calculating a reasonable velocity (what were the typical velocities you measured by blowing into the pitot probe connected to a manometer in Lab 2?).

# Running the experiment

Now that you've gotten used to controlling the servo and making measurements with the pressure transducer, it's time to write the code you'll use to run the experiment. The lab will involve determining **six total velocity profiles**, each obtained by making velocity measurements at different heights above the channel surface. You will do this at **two positions along the channel**, and with **three wind tunnel air speeds**, for a total of six velocity profiles.

Moreover, for every position at which you're making a velocity measurement, you'll want to make ~20 measurements, for two reasons. First, having many measurements to average will reduce the experimental error associated with each datapoint you report. Second, we do not know if the boundary layer will be laminar or turbulent--if it is turbulent, there will be *natural* fluctuations in the velocity (that may appear to be error at first glance!) that we need to average out in order to obtain the *average* velocity profile.

This may sound incredibly tedious. Luckily, we can make use of loops in Matlab to drastically reduce the amount of manual input we need to provide to the software as we're collecting data. Work with your group to write a Matlab script that can be run once per velocity profile you're obtaining (so you'll run it six times). Here is a suggestion for the structure of your loops:

```matlab
for ... % each position you want to move to
   
   % move the servo to this position
   % wait a few seconds for the velocity profile to stabilize
   
   for ... % the 20 measurements you want to make at each position

      % record the pressure

   end
end
```