# Q: Why would I want view the serial log?
**A:**
 Often community members will ask to see the serial output in order to help you troubleshoot a problem. Viewing the serial output log is one of the only ways to 'see' what the control board is doing from a software standpoint. It will contain information like: homing, errors, and current status.


# Q: When would I need to view the serial log?
**A:**
 This is not an exhaustive list, but some examples;
* Your OSSM doesn't home automatically.
* Your OSSM doesn't use the full length of available rail during homing.
* Homing takes too long.
* Your motor repeatedly enters a safety stop mode.
* To view the version of software you are running.




# Q: How do I view the serial log?
**A:**
 It depends on your operating system. See the below sections for Windows, Mac, and Linux. Click the Arrow next to the operating system name to expand the instructions.
<details>

<summary><h2>Windows</h2></summary>

> 1. Download [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) if you don't already have it. Note: Don't download it from anywhere else except the3 link provided. Download the 64-bit x86 installer and install it.
> 
> 2. Click 'Start' then type 'Device Manager' and open it. In Device Manager, look for 'Ports', click the down arrow to expand that section and mentally note what is there.
> ![How do I view the serial log_ · NightmareSyndrome_OSSM-Wiki Wiki](https://github.com/user-attachments/assets/9fa45ec1-1f1a-4837-894f-a0a2d257bdff)
> 
> 3. Use a USB cable to connect the OSSM board to your computer. You should also provide power to the OSSM board, the board will not be able to move the motor on USB power alone. Watch for any changes under 'Ports' in Device Manager. Note the COM Port number for the new device that pops up. It may say something like 'Silicon Labs (COMX)' where X is your assigned port number. We'll use COM12 for example's sake. Don't fret if your PuTTY does not look *exactly* like the one pictured here, as long as you change the 3 items described in step 4 below, you will be fine.
> 
> 4. Open PuTTY and change the connection type from 'SSH' to 'Serial', then enter your COMX Port in the 'Serial line' text box. Change the speed to '115200' In this example we would type 'COM12' exactly. Change the 'Close window on exit' settings to 'Never' using the radial buttons towards the bottom of the screen. Then, click 'Open'
> ![PuttySettings](https://github.com/user-attachments/assets/d24376b4-4e4a-42a7-be1b-6205b5a2b512)
> 
> 
>>  If you get a black box and nothing else, you can try resetting the OSSM board with the reset button on it while it is still plugged into USB.
> 
>>  If it is still empty or contains weird symbols then make sure you set the speed to '115200'
>>  ![Com12-Empty](https://github.com/user-attachments/assets/2b7b89ed-d758-4fa5-94f5-cb6d590259eb)
> 
>>  If it gives you a 'E0 - Timeout' Error after servo initialization and it goes no further than that, you did not plug your power supply into the OSSM board to power up the servo. Note: You have successfully begun reading the serial log at this point, but you want to have the servo powered on so it will try and home.
> > > ![NoPowerToServo](https://github.com/user-attachments/assets/2ac76a36-da0f-45fc-bf6d-7f723d6d64ed )
> 
> Here is what mine looks like when I am successfully reading the serial log and it has completed the homing process; "Found home - Ready to rumble!"
> ![FoundHome](https://github.com/user-attachments/assets/0a4ad34e-9948-4fc7-9df2-d3a4f9930a88)
</details>







<details>
<summary><h2>MAC</h2></summary>

> 1. Open Terminal, then type `ls /dev/cu.*` and make mental note of what is returned.
> 
> 2.Connect the OSSM board to your MAC. Click 'Allow' When it asks you if you want Silicon Labs USB to UART to connect.
> ![1](https://github.com/user-attachments/assets/003c6da7-7229-43c3-9080-b46b3301d08c)
> 
> 2. In the terminal window type `ls /dev/cu.*` again and note the new item that popped up. In my example it is 'dev/cu.usbserial-0001'
> ![2](https://github.com/user-attachments/assets/366db0b1-d56a-44aa-a886-370c36c2600e)
>
> 3. In the terminal window type `screen /dev/cu.usbserial-0001 115200`, making sure to replace my usbserial-0001 example with whatever new item you found in step two above.
> ![3](https://github.com/user-attachments/assets/a824c555-3988-4c40-8a89-2dc309f4552c)
>
> > If you get an empty response and it seems like nothing is happening, , you can try resetting the OSSM board with the reset button on it while it is still plugged into USB.
> 
>>  If it is still empty or contains weird symbols then make sure you set the speed to '115200' by including the speed setting at the end of the screen command.
>>  If it gives you a 'E0 - Timeout' Error after servo initialization and it goes no further than that, you did not plug your power supply into the OSSM board to power up the servo. Note: You have successfully begun reading the serial log at this point, but you want to have the servo powered on so it will try and home.
> 
> Here is what mine looks like when I am successfully reading the serial log and it has completed the homing process; "Found home - Ready to rumble!"
>![4](https://github.com/user-attachments/assets/1c6deb4e-02cc-4469-858a-56577fe9167b)

</details>

<details>
<summary><h2>Linux</h2></summary>
> 1. Coming soon

</details>
