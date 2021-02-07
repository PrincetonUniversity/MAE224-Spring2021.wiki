
# Objectives
* Refresh MATLAB coding skills.
* Learn to use MATLAB for symbolic integration.
* Write a short MATLAB script for numerically integrating using middle Reimann sums.

# Worksheet
You can find the worksheet [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab0/MATLAB_Worksheet.docx).

You can find the data for this assignment [here](https://github.com/PrincetonUniversity/MAE224-Spring2021/blob/main/Lab0/224_MATLAB_practice.txt). Hit 'raw' to see the data as a tab in your browser, save as a text file.


## Using MATLAB

You will need to download MATLAB. Follow the instructions found [here](https://princeton.service-now.com/service?sys_id=KB0011341&id=kb_article) to download MATLAB, install it, and activate your license (you get one for free through Princeton).

Once you have MATLAB installed, you will need to install the Symbolic Math Toolbox. To do this, click the Apps tab. Click 'Get More Apps'. This app is included with your Princeton license.

We recommend making a folder for your code and data inside your MAE 224 directory. Specific names will help a lot. It is also good to include date stamps in filenames.

If you have never used MATLAB before, you should look through some of the programs below and look at a few tutorials. You should also look at the [MATLAB help page](https://www.mathworks.com/help/matlab/). AI's can field additional MATLAB questions during office hours and lab sessions. You may also wish to reference the MATLAB [examples](https://github.com/MAE221/Thermodynamics-Lab/wiki/MATLAB-Tutorial) from the fall. 

## Useful Reference Scripts

```

    %Enter your photon name%
     name = 'myphoton';
     %Enter the unique access token for your photon%
     atoken = 'abc123';
     %Set the digital pin for the LED%
     dpin = 'D7';

    % Create a new Photon Object %
    g = Photon(name,atoken);
    % Display some info on your connected photon, Make Sure it is powered on!! %
    g.getConnectedDevices()

    % Check if device is connected %
    if g.getConnection
       
        g.digitalWrite(dpin,1); %Set digital pin hi
        pause(1)                %Wait 1 second
        g.digitalWrite(dpin,0); %Set digital pin low
        pause(1)

    end
```
