# Building & Export
In order for MSI Afterburner to see and use our Functions we want to Export I personally used [DllExport](https://github.com/3F/DllExport). <br>
The easiest way is to use the Quickstart Guide, which sets everything up in just a few steps: https://github.com/3F/DllExport/wiki/Quick-start <br>

From here on you select your Plugin **NOT ** the Helper, check "Installed" and choose x86 as Target below <br>
![grafik](https://user-images.githubusercontent.com/3627916/156866085-3c8392b7-a1db-4826-ad5e-7817d103ede9.png)

Now just click "Apply" and your Project is set up. Whenever you compile your Project successfully DllExport does its magic in the Background. <br>

At this point we only have to tell DllExport which Functions we want to export.<br>
As said in the Quickstart Guide, just define DllExport as attribute to the static Method.<br>

Now just compile and copy your files to `[...]\MSI Afterburner\Plugins\Monitoring`, restart MSI Afterburner and your plugin should show up in the "Hardware monitor plugins" window.