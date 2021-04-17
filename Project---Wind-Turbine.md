# Objective:
Design a turbine that can extract energy from the wind in a wind tunnel, following the Rules & Guidelines below.   

The remaining 3 weeks of labs are dedicated to the design and construction of the turbine. There will be a competition day sometime during the Reading Period, where all the lab groups will test their wind energy extractors.   

Like last semester, the “best” designs will get a treat: treat and definition of best TBD. 
# Rules & Guidelines  

-	Wind tunnel cross section: 2ft by 3ft  
-	Wind tunnel velocity: 20 m/s  
-	6 mm diameter on motor shaft (must use given start files for hub)  
-	Maximum swept turbine diameter is 15 cm.    
-	Limit on print time: < 8 hr  
-	The 3D printers we are using can be found in the fluids lab  
-	Must choose one of the 4 Cura print defaults  
-	The rotation vector must be aligned with the tunnel velocity. (i.e. turning clockwise when looking down the tunnel)  
-	*Note:* The RPM output that you will measure is the RPM of the motor. 1 RPM of the motor is equal to 3/4 RPM of the turbine. Do not forget to convert from the RPM of the motor to the RPM of the turbine when performing your calculations!

# Tools:
-	Each turbine must attach to the shaft in the wind tunnel   
-	Model your turbine in QBlade  
-	Design your turbine in CAD (CREO or Solidworks)  
-	To 3D print a part, you must generate the STL file and we (the TA's) will print the piece for you using the printers in the lab   

## Week 1: April 5 - 9  
Your objective this week is to experiment with the preprinted turbines and get an idea of what features you would like to see on your turbine. You will need to learn how to use the setup to construct your power curves. You have also been provided with CREO & QBlade tutorials, as well as some starter files for you to use. Ideally, you will have a first attempt at a turbine ready to print. **By the end of your lab period, you will need to submit your STL file to your TA for printing so you can have them next week at the latest**.
## Week 2: April 12 - 16  
Continue designing and experimenting with the turbine setup. Investigate the power generation of the blades you printed the week before, and figure out how to improve your design for next week. Submit another blade by the end of class.
## Week 3: April 19 - April 23   
Characterize your turbines and construct your power curves. This is your last lab period to test your design. You can either settle on using the current blades, or submit one final design (that will need to be tested on your own time).

## Wind Turbine Competition: April 26

# Analysis of a wind turbine

The first plot you can make is of the I-V curve for each velocity, which characterizes the behavior of the generator during the experiment.

Next, we'll compute the fluids-relevant quantities from the experiment. The following table gives the relevant dimensionless parameters that are used to characterize wind turbines.

**Parameter** | **Definition** | **Explanation**
--- | --- | ---
![](https://github.com/d008/MAE224/blob/master/equations/lab5%202.png)| _Power Coefficient_ | Power the turbine produces divided by the available power in the incoming wind  
![](https://github.com/d008/MAE224/blob/master/equations/lab5%203.png) | _Thrust Coefficient_  | Force acting on the turbine hub in the axial direction (same direction as free-stream velocity)    
![](https://github.com/d008/MAE224/blob/master/equations/lab5%204.png) | _Tip Speed Ratio_ | Ratio of the blade tip velocity to the free-stream velocity. Note that ω here is in radians/s, while the frequency obtained experimentally is in revolutions/s. 
![](https://github.com/d008/MAE224/blob/master/equations/lab5%205.png) | _Reynolds Number Based on diameter_ | This value does not change with rotational speed  
![](https://github.com/d008/MAE224/blob/master/equations/lab5%206.png) | _Reynolds number based on chord and on estimated local velocity_ | This value is the “local” Reynolds number, and changes at each radial station, r, which has a chord, c.  
![](https://github.com/d008/MAE224/blob/master/equations/lab5%207.png) | _Betz Limit Power_ | This is the theoretical maximum value of the power coefficient a turbine can produce.  

You will characterize each wind turbine you create by running tests in a wind tunnel. This involves **setting the velocity** in the wind channel _V_0_ and the **resistance of the load** to which the turbine is connected, and then measuring the **frequency** at which the generator rotates (which is 4/3 the frequency of the turbine rotation) and the **voltage difference** across the generator. Then, you will be able to calculate the **dimensionless power generated** C_p as a function of the operating conditions (the **tip-speed ratio** and the turbine-scale **Reynolds number**).

For each V_0 at which you run tests, calculate Re_D, and plot C_p as a function of TSR. To **compare with simulations**, calculate a typical value of Re_c for those conditions (using r=R/2 and the mean value of omega from all 10 measurements), and then update your polars in QBlade to simulate the 2-D airflow at this value of Re_c (if you didn't save the .wpa file for this blade design, try to come up with a design that resembles it). Be sure to update the extrapolations over all angles of attack! Move over to the **BEM** panel, and simulate C_p at the values of TSR you achieve experimentally. Export this data, and add it to your plots in Matlab to enable a comparison between experiments and simulations. 

To provide results that are relevant to the design of full-scale wind turbines, everything in your final plots should be **dimensionless**! This will enable you to determine if your experimental results are converged with respect to Re_D (ie, do all your C_p vs TSR curves collapse on top of each other, or is Re_D still important?).

Beyond the experimental data, you should include simulation results that can't be obtained experimentally. In particular, include the **thrust coefficient**, which gives the axial load exerted on the turbine by the wind. Additionally, look at the plots of the **angle of attack** vs. position along the blade for the various values of TSR. Where do they lie in relation to the stall point for your airfoil?

If your experimental data isn't ready by your lab session, or you wish to see results from a different design, you can download the blade design and experimental data from the demo rotor [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/tree/main/FinalProject).

# Final Report Guidelines
Final Report **due by 5pm on Dean's Date (May 5th, 2021)**. There are two components to the final lab report: an 8 page group report and a 3 page individual abstract and discussion.

## 8 Page Group Report
You and your lab partners will collaborate on the 8 page group report and hand in one single .pdf document (via email to the lab email address). Maximum length is 8 pages for the group section. It should include the following:

### Introduction
- Discuss scientific concept of the final project.
- Effectivelly present the objectives and purpose of the final project.

### Methods
- Describe how the experiments are run. Explain what kind of data is retrieved and how this is used to calculate TSR and C_P (show a figure of the raw voltage versus resistance here).

### Design Process
- Images and specifications (don't go overboard with the dimensions you give us).
- Calculation of the swept area--measured using CAD, a camera, or otherwise
- Why you chose this particular design.
- Explain the fluid mechanics of your design.
- What changed and why between your two rotor designs?

### Results
- Cp vs. TSR plots for all turbines.
- Qblade prediction of performance.

## 3 Page Individual Report
Each lab member is required to write a 3 page maximum report, also turned in to the lab email address as a .pdf document. The report should contain the following:

### Abstract
- Summarize your take on the turbine design process, this should cover the entire lab (group report sections and individual sections).

### Discussion
- Analyze the testing results.
- Compare with your predictions. Did they match? If they were different, why?
- How can the turbine design be improved?

### Conclusions
- Summarize the findings of the final project (don't just state what you did).