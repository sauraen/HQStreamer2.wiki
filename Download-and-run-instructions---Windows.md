# Download and run instructions - Windows

From the [main HQStreamer2 GitHub page](https://github.com/sauraen/HQStreamer), click the `Downloads` folder.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/1.PNG)

***

Click the `windows_x64` folder.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/2.PNG)

***

Click on `HQStreamer2.exe` if you just want the standalone program, or both the EXE and the VST3 if you want the VST3 plugin also.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/3.PNG)

***

Click `Download`.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/4.PNG)

***

Find `HQStreamer2.exe` in your Downloads folder or wherever you saved it, and double-click it. It may not show the `.exe` file extension.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/5.PNG)

***

If you get a security warning like this, click `More Info`.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/6.PNG)

Then click `Run Anyway`.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/7.PNG)

***

If you get an error message like this

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/8.PNG)

or like this

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/9.PNG)

go to [this page on the Microsoft website](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads). Under `Visual Studio 2015, 2017, and 2019`, download and run `vc_redist.x64.exe`. You may have to restart your computer after installing this. Then try running HQStreamer2.exe again.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/10.PNG)

***

HQStreamer2 looks like this once it's working.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/11.PNG)

[Click here](https://github.com/sauraen/HQStreamer2/wiki/Connection-instructions-for-client) to continue to the instructions for how to join a session as a client.

# VST3 plugin installation - Windows

Open a Windows Explorer (folder view) window and navigate to `C:\Program Files\Common Files\VST3`. If you haven't installed any VST3 plugins before, the VST3 folder may not exist within the Common Files folder. In this case, create a folder named `VST3` inside the Common Files folder.

Be careful not to accidentally use `Program Files (x86)` instead of `Program Files`.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/12.PNG)

***

Drag or cut-and-paste the HQStreamer2.vst3 file you downloaded in step 3 above into the VST3 folder. You will get a prompt like this. Click Continue.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/13.PNG)

***

Open your DAW of choice ([REAPER](https://reaper.fm/)). Create a new track and click the FX button to add a new effect to the track.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/14.PNG)

***

In the `VST3` (not `VST` or `VST3i`) category, choose `HQStreamer2 (Sauraen)`.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/15.PNG)

***

If HQStreamer2 does not appear in the list automatically, tell your DAW to scan for new plugins.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/16.PNG)

If there were issues with a plugin last time it was scanned (for example, if the plugin failed to load with an error message and then you installed the Visual C++ Redistributable described above), simply re-scanning will not reload it, you must clear the plugin cache and re-scan.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/17.PNG)

***

The HQStreamer2 VST3 plugin looks like this once it's working.

![Windows install image](https://github.com/sauraen/HQStreamer2/raw/master/Data/wiki/windows/18.PNG)

[Click here](https://github.com/sauraen/HQStreamer2/wiki/Connection-instructions-for-client) to continue to the instructions for how to join a session as a client.