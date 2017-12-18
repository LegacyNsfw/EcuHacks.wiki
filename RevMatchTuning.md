# Prerequisites

Add the new parameters to your logger.xml file.

Add the ECU definition XML file to EcuFlash's definition directory.

# Basic Tuning

This section covers adjustments that need to be exactly correct for each car. Eventually we'll have enough examples of tuned ROMs that we can copy these from one car to another and be pretty confident that they'll work well, but for now you should expect to adjust them manually for every car.

## Gear Multipliers.

In order to determine what gear you're in, the ECU is constantly computing the ratio between wheel speed and RPM. From the factory, your ECU compared that ratio to a set of thresholds to determine what gear you're in. For rev-matching it needs to know the actual multiplier for each gear, rather than the thresholds between the gears.

So, select the "Rev Match Gear Multiplier" and "Gear Position" parameters, and make a log where you run through every gear.

The use the values from that log to fill in the "Rev Match - Gear Multipliers" table in your ROM.

## Throttle Plate Angle - Coarse Tuning

Rev matching requires a table that tells the ECU how much to open the throttle to achive a desired RPM. The values that are in this table are just a starting point - they worked for me, but they will probably need some adjustment to work for you.

First, make a data log that just shows you idling for a few seconds and then slowly increasing throttle until RPM rises to 7000 (or whatever maximum you want). Then use the values from that log to adjust the values in the Throttle Plate Angle table.

## Throttle Plate Angle - Fine Tuning

The rev match code has a calibration mode to help you get the Throttle Plate Angle table just right. To enter calibration mode:

1. Flash a ROM that has the Enable Calibration Feedback switch **disabled**.
1. Warm up the engine. The will not enable rev matching or calibration unless the coolant is at 160F / 71C or higher. The ECU only knows your water temperature, but you should make sure the oil is warm too, by driving for at least 5 minutes after the coolant warms up.
1. Aim the car at something that won't move if you hit it - preferably a boulder larger than your car. If you screw this up, that should hurt you and your car, but nobody else and nobody else's car.
1. Put the car on jack stands. You're about to do something functionally equivalent to forcing your gas pedal down with a stick against the seat. You really, really don't want the car to go anywhere during this process.
1. In the logger, select the "Rev Match Target Downshift RPM" and "Rev Match Throttle Plate Target" parameters, and start the logger.
1. Make sure that rev matching is enabled, by holding the "cancel cruise control" switch for at least one second.
1. Release the cruise-cancel switch.
1. While the car is in neutral, hold the brake pedal (**firmly**) and the cruise-cancel switch for five seconds. The clutch pedal must NOT be pressed during this period.

You might notice the idle changing from whatever your normal idle speed is (by default, 750 RPM), to whatever the lowest value in the throttle plate angle table is (by default, 1000 RPM).

**To exit calibration mode:** Release the brake, press the clutch, or move the shifter out of neutral. Any one of those things will suffice. You don't have to do them all. RPM will drop back to your normal idle speed.

Again, hold the brake pedal firmly. It is rather unlikely that your car will leap forward, because it is in neutral, and on jack stands, and aimed at a boulder, but you're really screwed if it somehow goes into gear with the tires on the ground while it's in calibration mode. Seriously, don't **** this up.

While in calibration mode, you can make small changes to the throttle opening angle by pressing the "accelerate/resume" and "set/coast" cruise-control switches. 

While in calibration mode, you can select a different RPM target by holding the "enable cruise" button while using the accel/coast switches. 

Get the car to maintain each of the RPM targets in the Throttle Plate Angle table for a couple seconds, then exit calibration mode.

Use the data in the log to update the Throttle Plate Angle table.

