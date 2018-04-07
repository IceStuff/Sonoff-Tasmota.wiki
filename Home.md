Welcome to the Sonoff-Tasmota modified as a Standalone Thermostat wiki!

Modified by IceStuff / Paul Butland and based on Hard Thermostat by nambuco / Paulo H F Alves.  Built on Sonoff-Tasmota version 5.12.0g by Theo Arends.  Many thanks to the awesome work completed by Theo Arends and the initial thermostat work completed by Paulo H F Alves.

Currently this firmware only works with Sonoff TH models.  Reason being, I only have this model & Sonoff Basic.  The temperature sensor must be on GPIO 14 and will select the first sensor.

To enable this mode in via the webserver, select Sonoff TH model and correct sensor on GPIO 14 under Configure Module.  Once this is done, a new button named "Thermostat Settings" will appear on the main page of the webserver.

On the Thermostat Settings page, there are four setting which can be modified.

Module Control Type
- 00 Disabled = This will disable the stand along thermostat function, allowing the Sonoff module to work as it does without this mod.
- 01 Cooling = The relay will close when the actual temperature is higher than the temperature setpoint.
- 02 Heating = The relay will close when the actual temperature is lower than the temperature setpoint.

Temperature Setpoint
- This is the setpoint/target temperature in (C) the user wants the controller to achieve.
- Allowed range is -100 - 300 via webpage (except -0.99) or -10,000 - 30,000 (except -99) via MQTT.

Temperature Hysteresis
- This is the temperature hysteresis in (C) allowing the gap between turn on and turn off.  This value should not be 0 C unless you have a good reason.  This will cause the relay to "chatter" when the temperature is at setpoint.
- Allowed range is 0 - 300 via webpage or 0 - 30,000 via MQTT.

Minimum Time To Remain Off
- This is the minimum time the relay must remain off in seconds before turning back on.  This will prevent "chattering" of the relay if the temperature changes quickly or temperature hysteresis is too low.
- Allowed range is 0 - 60,000 via webpage or MQTT.

MQTT Commands

There are four commands accepted via MQTT commands:

TCMODE = Thermostat Control Mode
- 0 = Disabled = This will disable the stand along thermostat function, allowing the Sonoff module to work as it does without this mod.
- 1 = Cooling = The relay will close when the actual temperature is higher than the temperature setpoint.
- 2 = Heating = The relay will close when the actual temperature is lower than the temperature setpoint.

TCSP = Thermostat Control Setpoint
-10000 to 30000 = This is the setpoint/target temperature in (C) times 100.  Example 15 C setpoint would be sent as 1500.

TCHYS = Thermostat Control Hysteresis
0 to 30000 = This is the temperature hysteresis in (C) times 100 allowing the gap between turn on and turn off.  Example 2 C setpoint would be sent as 200.

TCOT = Thermostat Control Relay Minimum Time To Remain Off
0 to 60000 = This is the minimum time the relay must remain off in seconds before turning back on.  Example 1 hour would be sent as 3600.

Usage Examples

Control heater with a fan in a room.
TCMODE = 2
TCSP = 2000
TCHYS = 200
TCOT = 60

In the above example, the relay will operate in heating mode, meaning the relay will be closed when the temperature is below the setpoint.  Assume the current temperature is 15 C, the relay will remain closed until the temperature reaches 20 C.  With the hysteresis set at 2 C, the temperature will need to drop to 18 C before the relay will close again.  Also the relay will need to be off (the time it takes the temperature to drop from 20 C to 18 C) at least 1 minute (60 seconds).

Control fan in a barn to cool the area.
TCMODE = 1
TCSP = 1800
TCHYS = 200
TCOT = 300

In the above example, the relay will operate in cooling mode, meaning the relay will be closed when the temperature is above the setpoint.  Assume the current temperature is 25 C, the relay will remain closed until the temperature reaches 18 C.  With the hysteresis set at 2 C, the temperature will need to rise to 20 C before the relay will close again.  Also the relay will need to be off (the time it takes the temperature to rise from 18 C to 20 C) at least 5 minute (300 seconds).

All of the control code is located in thermostat.ino.  To reduce cycle load, due to the slow read of the temperature sensors, instead of running every second, the define TEMPERATURECHECK setting determines how often the control code is processed.  By default, TEMPERATURECHECK is set to 10, meaning the temperature is checked every 10 seconds and the control code is processed.

If you find any bugs or suggestions to improve the code, please let me know and I will do my best to implement the changes and fixes.

TODO:
- Currently only controlled by temperature.  I will be adding control by humidity for sensors that offer humidity as well.  I see this request for greenhouses.