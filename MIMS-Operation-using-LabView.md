**_Notes:_**
* _Always Lock the computer when you are done (whether or not a run is going on), but be careful not to Log Off._
* _When switching the intake with the splitter valve always make sure that the MIMS is in “Standby” mode (see below) so that if there is a sudden change in pressure it will not affect the mass spec._
* _When cleaning the system with 10% bleach make sure that the MIMS is disconnected and in Standby mode with the green, manual isolation valve shut and be sure to run ample fresh water through after._
* _With the manual isolation valve (the green, round, manual valve) closed the pressure will be ~1x10^-8 Torr. This is normal because no gas is entering the system._
* _If you have any questions see the User Manual. These instructions can largely be found on pages 24-30 of Section 2._


**From standby mode (the Standby button in the series of vertical buttons on the MIMS will be lit up):**
* Make sure splitter valve is pointing in the correction direction (either intaking from pump or from the other sample line when calibrating or doing a membrane cleaning). This valve is located below the membrane and behind the monitor of the computer.
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/InkedIMG_5982.jpg)
* Hit “Inlet Pre Vac” button (above “Standby” button).
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/InkedIMG_5980_InletPrevac.jpg)
* The pressure may modulate a little but the “Inlet Pre Vac” button should turn off and the “Sample Mode” button (white) should light up--this means that the solenoid valve is open.
* If the “Sample Mode” button does not light up then check the connection of the vacuum to the display--unplug and replug the gray USB cord hooked into the bottom of the corrugated box (3 inches by 3 inches by 1 inch) that says, among other things, Edward upside-down. This is near the silver cylindrical manifold. The cord runs under the metal housing and you have to reach behind and under that to unplug and replug it in.
* When pressure indicator reads <9x10^-5 Torr, slowly open green, round, manual isolation valve near the membrane (rotate to the left until loose). The system may switch back to “Standby” mode. Just wait until the pressure stabilizes again and then hit “inlet Pre-Vac” again.
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/InkedIMG_5977.jpg)
* Wait for the pressure to stabilize somewhere between 1x10^-6 and 4.99x10^-6 Torr. It may take several minutes. (If it is higher than this then connecting the instrument may damage the membrane.)
* Turn RC Interface rocker on--the status light will be red at first but then should turn off. You will hear a beep about the time that it goes off as well. Once the red status light is off then you can proceed to the next step.
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/Inkedimage1_LI_RC_On.jpg)


**Identifying Peaks (or reestablishing connection with MIMS if you did a force shut down)--3 steps:**
* **These steps should be done monthly or if you do a force stop of the LabView software that leaves the com port open--you will know this because the RC interface lights won’t turn off**
* **These steps will establish a connection with the MIMS, do a broad scan that you can identify the center peak for gases of interest and the RC interface lights will turn off when you shut down MasSoft 7:**

***

**1. MSIU Test**

* Connection = USB
* Settings = USB
* Port = COM3
* Baud Rate = 921600
* Data Bits = 8
* Parity = None
* Stop Bits = 1
* Test Drop Down → Start Identity Request
* _You should see something like this:_
**************************************************
    Task:       Get Identity
    Connection: USB
    Port:       COM3
    Baud Rate:  921600
    Data Bits:  8
    Parity:     N
    Stop Bits:  1
**************************************************
    MSIU ID            :"HAL RC RGA 201 #16037"
    MSIU Name          :"HAL RC RGA 201 #16037"
    MSIU Release       :"Release 7.13, 10/01/2017, 107724h"
    MSIU Configuration :"wr16037a.cnf, 20/06/2018, 15:41, HAL 9, University of California, San Diego RGA 200 R7.13"
    MSIU MAC Address   :0:1:C0:16:92:74
    MSIU IP Address    :169.254.146.116
    MSIU Static IP     :0.0.0.0
**************************************************
* Close out of the window by clicking the red X in the upper right corner
* _Note: A file will be made and saved to the Desktop called, “MsiuTest.txt” -- this will be important for the next few programs that we open._

**2. Comms Configuration**


* Allow changes → Yes
* Click on MasSoft 7
* Can check that settings are correct by clicking on Configure an existing instrument (not necessary every time):
     * Make sure you are configuring:
          * Instrument: WR16037
     * Click Next
     * Make sure WR16037 is selected
     * Click Next
     * Click on Hal7
     * Click Next
     * Click on USB
     * Click Next
     * Make sure COM3 is selected
     * Click Next
     * Settings should all be listed
     * Click Next
* Click on “Select instrument for re-interrogation” and click Next (this has to be done every time)
     * Make sure you are configuring:
          * Instrument: WR16037
     * Click on “Exit configuration utility” and click Next
     * Make sure “Start MasSoft7” is selected
     * Click Finish

**3. MasSoft 7 will start automatically (assuming you didn’t unclick the box when opening Comms Config)**
* Click on Profile Mode
     * Mode = RGA
     * Detector = Faraday
     * Make sure Start scanning is NOT selected
     * Start mass = 15 
     * Stop mass = 50 (you are trying to get N2 (~28), O2 (~32), and Ar (~40))
     * Samples per amu = pick something that has pretty high resolution but goes fairly fast (4 or 5 amu is usually good, but you can go higher)
     * Click OK
* Windows will pop up -- one with the scans and one with the loop that the program is running
* Click on the Green button at the top of the screen to initiate scanning
* Note: You may need to zoom in to see the peaks. To do this simply draw a box around where you want to view.
* If you need to change which filament is in use then select the window with the for loop, double click on the box titled, “Global: RGA”, at the bottom of the screen there are boxes for Filament 1 (F1) and Filament 2 (F2). The blue one is not in use while the red on is in use. Click on them until the desired Filament is in use. Click OK to get rid of that window.
* When you have run a number of scans then click on the yellow button at the top of the screen to finish the scan you are on (Note: the RC Interface lights will turn off when the scan is finished) and you will hear a slight click.
* Use the zoom feature (drawing boxes) to zone in the peaks for N2, O2, and Ar and make note of them. To zoom back out drag corner to corner.
* You can also toggle through different scan cycles by hitting Views → Properties → Mode → Historical Data.
* Close out of software by clicking on the red box in the upper right corner
* RC interface lights should turn off when you close MasSoft 7

***

**Click RunMIMSLibrary (this will open LabView):**
* Click on “MIMS-2019_Bowman_O2_Ar_DMS_Temp_Current.vi”
* (Note: DMS is has been taken out)
* Make sure toggle switch is switched to "On"
* If you need to change the peaks for H2O, N2, etc, then do so now. (Do not change for VOCs.)
* Click on "Run" arrow in the upper left corner (RC lights will turn on and data will start to be recorded).
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/InkedIMG_5979.jpg)
* Watch plots to make sure data is being recorded (it should be recorded in C:\Users\bowman-lab\Desktop\MIMS_Data).
* When calibrating you can write a note in the comments section to denote, for example, when 100% or 0% saturation starts.
* When finishing a run toggle the switch to "Off", do NOT force stop by pressing the Stop hexagon on the upper left-hand corner--comm port will get stuck open and you will have to go through Steps 1-3 to reestablish a connection and shut down the MIMs.
* (The only time that you should force shut down is if the code hits some sort of error and the toggle switch does not work because the code is literally stuck.)
* When the run is done the RC lights will switch off (they will not switch off if you do a force stop).

***

**Stopping Run and Turning Off**
* Gently stop run by toggling switch to “Shutdown” in LabView
* Hit “Standby” button on MIMS
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/InkedIMG_5980_Standby.jpg)

**If Leaving Off For An Extended Period of Time**
* Rotate green valve so it is shut (to the right) and...
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/InkedIMG_5977_2.jpg)
* Turn RC rocker switch to “Off”
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/Inkedimage1_LI_RC_Switch.jpg)


**If Pump is being pulled**
* You can unhook the air-hose from air compressor
![](https://github.com/bowmanlab/MIMS/blob/master/MIMS_Pictures/Inkedimage3_LI_Airhose.jpg)
* Follow cleaning protocol "Cleaning Membrane and Tubing" and see how to dismantle the pump to clean and reassemble "Pump Assembly"





