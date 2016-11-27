In some circumstances the tools provided by the software might not succeed in automatically (un-)installing/upgrading the drivers needed for the software to function properly. By following the guide below, you can manually clean your system from any toolkit residuals and start over fresh.

**These steps require administrative rights!**

# Stop and remove the service

Open the `Run` dialog by either pressing the key combination `Win + R` or via `Run` menu entry in the `Win + X` menu (Windows 8 or later):

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/da4a00b7-4950-418d-8984-5ebf669a5240/04.12.2016-16.12.png)

Type in `services.msc` and click OK:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/f19eade4-4baa-4c01-b143-345710c857e6/04.12.2016-16.13.png)

In the Services console, locate the service called `SCP DSx Service` and stop it:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/879b5eaa-f640-4e79-98f2-a1875b9379c6/04.12.2016-16.15.png)

Open an elevated command prompt:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/9235afd9-66e9-44fa-bded-5118648f7dba/04.12.2016-17.17.png)

In the upcoming prompt enter `sc delete Ds3Service`:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/e84c77e9-88ce-4e57-8306-1f9488b4c3e9/04.12.2016-17.19.png)

# Remove device drivers

Ensure that all devices used by the toolkit are plugged in. Then open the Windows Device Manager (ether via `Win + X` or `Win + R` entering `devmgmt.msc`):

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/74dc9603-e9ff-43ad-8c22-26836b7b01bd/04.12.2016-16.10.png)

The next steps depends on the version of the toolkit you had installed. If there's a node called `libusbK USB Devices`, expand it:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/0ac4ede7-3731-4284-9761-559a0a819043/04.12.2016-16.35.png)

Right-click on every device and select `Uninstall`:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/73eac966-f075-43b0-87fd-71c0da6061db/04.12.2016-16.42.png)

When asked to confirm the removal, don't forget to tick `Delete the driver software for this device.`:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/a8dc2902-5c87-4137-9286-a258bb8cf501/04.12.2016-16.44.png)

Repeat these steps for every device on the node. **Don't unplug the devices during this process!** Then click the following icon to scan for hardware changes:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/e7a351c9-61a6-4e55-9f02-bcc4132e0c9f/04.12.2016-16.48.png)

Now the removed devices should get equipped with their proper default drivers and the `libusbK USB Devices` node should've vanished.

**If they still appear under `libusbK USB Devices`** you need to repeat these steps multiple times until success, that's because the Windows Driver Store can hold multiple copies of the driver files and re-assign them if not deleted.

Now, if there's a node called `Universal Serial Bus devices`, expand it and repeat the un-installation steps for every device listed:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/992243ca-a01b-4e08-93ab-04daa9c72277/04.12.2016-17.42.png)

# Remove virtual bus driver

In Windows Device Manager, expand the `System devices` node:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/5b21616a-5abc-486d-b27b-c1c659a2c4d3/04.12.2016-17.00.png)

Scroll down 'till you locate a device called `Scp Virtual Bus Driver`:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/71e32ef0-5073-4a4b-8323-a65a501dae3c/04.12.2016-17.04.png)

Right-click it an `Uninstall`:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/193e3692-a072-46fa-9e2e-11aca3d86790/04.12.2016-17.05.png)

Don't forget the check-box:

![](http://content.screencast.com/users/Nefarius/folders/Snagit/media/217b67e3-e41a-4691-a448-9adb95794496/04.12.2016-17.06.png)

If prompted, please reboot your machine.