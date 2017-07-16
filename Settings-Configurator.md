# Settings

The settings page provides the ability to configure some settings in the DisplayConfiguration class, as well as to select and test a bluetooth scantool connection. To access the settings page, right tap the main gauge panel with a finger or mouse:

```
Tinast Settings
--------------------------------------

Selected Scantool:    OBDLink MX [Test]
Connection ok.

PID Settings
-------------------------------------
Boost PID: Obd2
AFR PID: Obd2
Load PID: OBD2
Oil Temp PID: Subaru
Coolant Temp PID: OBD2
Intake Temp PID: OBD2

Report Settings
--------------------------------------
Atmospheric Pressure (PSI): 13.9
Maximum Boost (PSI): 10
Maximum Idle Load: 25%
Oil Temp Range: 160 to 240 degrees
Coolant Temp Range: 160 to 240 degrees
Intake Temp Range: 33 to 170 degrees

Elm327 Settings
---------------------------------------
Aggressive timing: On
Max PID reports at once: 6

[Save Settings]
Settings saved.

```

Once settings are validated and saved, the configuration factory will fire an event exposing the appropriate OBD2 driver and display configuration object. The event may be fired multiple times during program runtime, and if the program has been launched after the scantool is selected the first time, will fire automatically on startup.
