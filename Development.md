# Development

MSI Afterburner expects 4 functions to call the plugin.
In order to Export those methods all need to be static and must have the exact Header as seen below.


## SetupSource
SetupSource is called to either check if global or sensor-specific are possible and to trigger said customization, fully handled by the plugin.

Following behaviour can occur:
* Check if customizations are possible and the corresponding button should be enabled (hWnd is Zero)
     - In the "Hardware monitoring plugins" window, when the plugin is selected (dwIndex is 0xFFFFFFFF)
     - In the Monitoring Tab, when a Sensor created by the plugin is selected (dwIndex is the actual Sensor index)
* When the Button is pressed, that has been previously checked (hWnd is not Zero)
     - In the "Hardware monitoring plugins" window, when the plugin is selected (dwIndex is 0xFFFFFFFF)
     - In the Monitoring Tab, when a Sensor created by the plugin is selected (dwIndex is the actual Sensor index)


```csharp
        public static bool SetupSource(uint dwIndex, IntPtr hWnd)
        {
            if (hWnd != IntPtr.Zero)
            {
                if (dwIndex == 0xFFFFFFFF)
                {
                    //global plugin setup
                    return true;
                }
                else
                {
                    //specific data source setup
                    return false;
                }
            }
            else
            {
                if (dwIndex == 0xFFFFFFFF)
                {
                    //global plugin check
                    return true;
                }
                else
                {
                    //specific data source check
                    return false;
                }
            }
        }
```

## GetSourceNum
This function could be called at any time and should return the count of how many Sensors the plugin provides. <br>
The returned count is used in other functions to enumerate all available sensors.

```csharp
        public static uint GetSourcesNum()
        {
            return (uint)1;
        }
```

## GetSourceDesc
This function can also be called at any time in order to receive what the Graph should look like for a specific sensor. <br>

dwIndex is the Sensor Index that MSI Afterburner requests the Description for. <br>
pDesc is already initialized and needs to be filled. Make sure to check the Helper Descriptions about which fields are required. <br>
<br>
I didnt test what dwID does, but from the official samples it seems like another source for a already existing sensor can be supplied (as seen in the CPU Sample).

```csharp
        public static bool GetSourceDesc(uint dwIndex, ref MSIAfterburner.Monitoring.SourceDescription pDesc)
        {
            if (dwIndex >= 0)
            {
                pDesc.szName = "Test Sensor 1";
                pDesc.szUnits = "°C";
                pDesc.szGroup = "Test Group";

                pDesc.dwID = SourceIDPluginEnum.Misc;
                pDesc.dwInstance = 0;

                pDesc.fltMaxLimit = 100;
                pDesc.fltMinLimit = 0;

                return true;
            }

            return false;
        }
```

## GetSourceData
MSI Afterburner peridiodically calls this method with the previously suplied index to poll the current sensors value.<br>
Just like before dwIndex is the index of the sensor that is requested.

```csharp
        public static float GetSourceData(uint dwIndex)
        {
            if (dwIndex >= 0)
            {
                return (float)42f;
            }

            return 0f;
        }
```