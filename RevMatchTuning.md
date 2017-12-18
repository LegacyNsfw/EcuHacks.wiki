# Prerequisites

Add the new parameters to your logger.xml file.

Add the ECU definition XML file to EcuFlash's definition directory.

# Gear Multipliers.

In order to determine what gear you're in, the ECU is constantly computing the ratio between wheel speed and RPM. From the factory, your ECU compared that ratio to a set of thresholds to determine what gear you're in. For rev-matching it needs to know the actual multiplier for each gear, rather than the thresholds between the gears.

So, select the "Rev Match Gear Multiplier" and "Gear Position" parameters, and make a log where you run through every gear.

The use the values from that log to fill in the "Rev Match - Gear Multipliers" table in your ROM.

# Throttle Plate Angle - Coarse Tuning

Rev matching requires a table that tells the ECU how much to open the throttle to achive a desired RPM. The values that are in this table are just a starting point - they worked for me, but they will probably need some adjustment to work for you.

First, make a data log that just shows you idling for a few seconds and then slowly increasing throttle until RPM rises to 7000 (or whatever maximum you want). Then use the values from that log to adjust the values in the Throttle Plate Angle table.

