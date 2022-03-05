Q: The Plugin says "There is no description available for this plugin" when selected in the "Hardware monitor plugins" Window. How can I set a message there? <br>
A: I honestly dont know. I looked through the Samples and wasnt able to find a ways to supply MSI Afterburner with a message for this field in the 10mins I looked for it.

Q: I added my Plugin and enabled it but MSI Afterburner just closed and now I cant open it anymore. <br>
A: You either did something wrong while [GetSourceDesc](https://github.com/BLNJ/MSIAfterburner.Monitoring/wiki/Development#getsourcedesc) was called and/or a Exception was thrown anywhere. From here on you can build a little logger and encapsule everything in try-catch blocks to find out exactly what happened

Q: Can you do [insert idea here]? <br>
A: Probably not, I only started this to add the T-Sensor from my Motherboard to MSI Afterburner without having to pay for HwInfo, so good luck with your own project :-)