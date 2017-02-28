[**Download the file Click Here!!!!**](http://adf.ly/1kX3RZ)

Hi im bringing not an issue but a SOLUTION so as i know every almost user came here first to see a solution for their problems im writing that.
First of all thanks to @nefarius   for this great software and his great hard work.

The file ScpControl.dll here is for the version 1.7.277.16103 so first check if your version is that and this modded file can fix a lot of fake PS3 controllers that one that are being selled as an original one but its not.
**WARNING:** THIS FIX MAYBE NOT WORK FOR EVERY FAKE CONTROLLER AND MAYBE CAN BRAKE THE CONNECTIVITY WITH THE GENUINE ONES, YOU HAVE TO TRY AND TEST.
BEFORE YOU DID ANY MODIFICATION PLEASE MAKE A BACKUP OF THE FILES YOU HAVE TO CHANGE.

**1-** Download the [file on the link](http://adf.ly/1kX3RZ) is on .zip format extract the **ScpControl.dll** copy and paste on the ScpToolkit folder instalation and replace it, start the **ScpToolkit Stand-alone Server** and connect your controller with the USB press the PS button when the LED stop flashing wait a little then disconnect the USB cable and  its DONE!! Bluetooth connected, cry a little bit and thank me for that :p.
You have to do that with SCP service stopped and none of the Scp applications running ALL STOPPED.

**Note:** If you replace the file ScpControl.dll and you cannot make it work follow these next steps.

**Optional Steps**
**2-** Go to your Device Manager and search for your **bluetooth adapter** right click on it open the **Properties** look at the **Hardware** tab and click **Properties** again and **Details** tab click on the dropdown list search for **GUID class device** copy the whole string and paste it on the **ScpControl.ini** file on the folder instalation at the **[Bluetooth Dongles]** in this format 
i.e (DeviceGuid = {The Number of you GUID here}).

**3-** Repeat the 2 step until it came to properties of your bluetooth adapter and on the **Details** tab on the dropdown list search for **Hardware IDs** Copy the whole string of the two and paste it on the ScpControl.ini file at the **HIDs of supported bluetooth dongles** in this format
i.e (HardwareId = USB\VID_0BDA&PID_8723&REV_0200
     HardwareId = USB\VID_0BDA&PID_8723) *Thats an example use it your device ID sure right!!

**4-** Repeat the 2 and 3 step for your **PS3 controller** in the device manager selecting it intead of your bluetooth adapter and paste the strings of the **GUID** at the **[DualShock 3 Controllers]** and the **Hardware IDs** to the **HIDs of supported DS3 controllers**  in the same format as described before on the ScpControl.ini file.

So thats all, i expect you all can fix the problems with bluetooth of your controllers with this modded fix just to remember:
VERSION OF THE FILE IS  **1.7.277.16103** **SO JUST WORK AT THE SAME SCP TOOLKIT VERSION!!!!!!**

**NOTE:** If this modded dll is not working for you maybe your almost original controller is a PANHAI one of the most selled out there, so if is your case **[Download this for PANHAI controllers](http://adf.ly/1keG9V)** (Works on version 1.7.276 and 1.7.77)