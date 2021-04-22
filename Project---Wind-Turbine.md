# Objective:
Design a turbine that can extract energy from the wind in a wind tunnel, following the Rules & Guidelines below.   

The remaining 3 weeks of labs are dedicated to the design and construction of the turbine. There will be a competition day sometime during the Reading Period, where all the lab groups will test their wind energy extractors.   

Like last semester, the “best” designs will get a treat: treat and definition of best TBD. 
# Rules & Guidelines  

-	Wind tunnel cross section: 2ft by 3ft  
-	6 mm diameter on motor shaft (must use given start files for hub)  
-	Maximum swept turbine diameter is 15 cm.   
-	The maximum print time (estimated by the lab printer) is **12 hours**; your TA may ask you to reduce the number of blades or their thickness
-	The rotation vector must be aligned with the tunnel velocity. (i.e. turning clockwise when looking down the tunnel)  
-	*Note:* The rotation rate output that you will measure is the rotation rate of the motor (in revolutions per second). **1 revolution of the motor is equal to 3/4 revolutions of the turbine.** Do not forget to convert from the rotation rate of the motor to the rotation of the turbine when performing your calculations! Also, remember that omega is in radians/second, so you need to convert this value further.

# Tools:
-	Each turbine must attach to the shaft in the wind tunnel   
-	Model your turbine in QBlade  
-	Design your turbine in CAD (CREO)  
-	To 3D print a part, you must generate the STL file and we (the TA's) will print the piece for you 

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
You and your lab partners will collaborate on the 8 page group report and hand in one single .pdf document. The maximum length is 8 pages for the group section. It should include the following:

### Abstract
- In a paragraph, summarize the purpose of the project, the methods you employed (simulations and the testing of scale models), the course of your design process, and the final results you obtained.

### Introduction
- Cite at least three references in your Introduction. To motivate the work, discuss the **current state** of wind power and projections of its **future use**. Discuss some of the considerations that engineers designing wind turbines must consider. Additionally, discuss how dimensional analysis can be used to **scale** fluids problems to laboratory-scale experiments that yield useful information.
- Discuss the **purpose** of the project: what is the objective in mind when designing your wind turbines?

### Experimental Methods
- Describe how the experiments are run. Explain what the "raw" data obtained in the wind tunnel consists of, how it is retrieved, and how it is used to calculate TSR and C_P. To do this, show a plot of the voltage vs. resistance for one of your turbine designs at one wind speed.

### Design Process and Results

This section should synthesize the results you obtained for each design with explanations of the thought process that led to the changes you implemented in each design. Start by explaining that the design process involves experiments and simulations, and describe the general process of how the simulations in QBlade are carried out.

**For each turbine blade design** you have which spins, show and discuss the following information (it'll help to organize this with sub-sections for each design):
- Images and specifications of the turbine design.
- One plot of **C_p vs. TSR**, including data for each Re_D at which you have results (remember to convert the given generator rotation rate to the angular frequency of the blade!). If you have data for two values of V_0, for example, this plot should have four curves on it: the experimental results and the QBlade results for each Re_D (ie for each V_0). To make results generalizable, **everything in this plot** (the data on the axes and the legend) should be **dimensionless**. (If your QBlade C_p values become negative, you don't need to show these values; you can set the _y_-limits of the plot to just show the positive values and discuss in the text that the negative values aren't shown.)
- Discuss the conditions at which the turbine performs best, as well as differences between the experimental and simulation results. If you have data for multiple Re_D, discuss if your data suggests a dependence on Re_D (ie, the two datasets do not overlap), or if results are converged with respect to Re_D.
- Show and discuss the plots of the **thrust coefficient** vs TSR.
- Discuss the **fluid mechanics** of your design. Why did you choose the blade design you did and the number of blades? In doing so, show a single plot of the **angle of attack vs. the radial position** along the blade for a couple different values of TSR (as discussed in the lecture, the AoA is dependent on TSR, as it sets the flow around the blade). Discuss where the AoA at various positions along the blade is in relation to the stall point.

We're conveying a lot of information in this section: we have simulation and experimental results at various value of Re_D for multiple turbine blades, often shown together in the same plots. To make the report easy to follow, try to be **consistent in how you represent each type of data**: for example, you may choose to always use open markers to represent QBlade results and filled-in markers to represent experimental results, and the color of the markers may represent the Reynolds number.

If your model didn't spin, discuss why you think this was the case. Between the discussions of each turbine design, discuss **what you changed** in the design and why.

After having discussed all of your designs, produce plots that compile data from your various designs to **compare the experimental results** of your designs. For instance, if you changed the number of blades between each design, you may choose to plot and discuss the maximum C_p value vs. the number of blades. The specifics of what you include in this section will vary based on your results and the design choices you made, but it should succinctly and effectively summarize the evolution of your turbine design.

## 3 Page Individual Report
Each lab member is required to write a 3 page maximum report. The report should contain the following:

### Discussion
- Discuss how the **experimental results you obtained compared with the simulation results**. Did they match? If not, what might be some reasons why? (Specifically, what is happening in the experiment that is not accounted for in QBlade?)
- How do the conditions you ran tests at compare to conditions at which modern full-scale wind turbines operate? Discuss this in terms of the **dimensionless numbers** we have used. How does the performance of your turbine compare to full-scale ones?
- Why might the optimal design you arrived at not resemble modern full-scale wind turbines?

### Conclusions
- Summarize the **findings** of the final project (don't just state what you did).
- How can your turbine design be **improved**? Discuss the changes you would make had you been able to make an additional design iteration.

## If some of your designs didn't spin

If some of your designs didn't spin, follow these guidelines (with the results in the Group section and discussion in the Individual section):

**3 spinning designs:**
- Discuss each design as explained on the Github page
- Compare them as explained

**2 spinning designs:**
- Discuss the first design (specs and QBlade results) and why it didn't work
- Discuss each working design as explained on the Github page
- Do a comparison as explained (relying on the Qblade results for the first one, but still including experimental data for the second two)

**1 spinning design:**
- Discuss the two designs that didn't work (specs and QBlade results) and why they didn't work
- Treat the demo data as your "first design" so you have two working ones, and discuss each working design as explained on the Github page
- Do a comparison between some design parameters and the output to see how it changes with the iterations (either between the demo and the working one, or the two failed ones and the final one, relying on the Qblade results for the first two)