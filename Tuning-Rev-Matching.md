# Prerequisites

Add the new parameters to your logger.xml file.

Add the ECU definition XML file to EcuFlash's definition directory.

# Highest Priorities

This section covers adjustments that need to be exactly correct for each car. Eventually we'll have enough examples of tuned ROMs that we can copy these from one car to another and be pretty confident that they'll work well, but for now you should expect to adjust them manually for every car.

## Target RPM Limits

Just make sure these are sane for your car. In particular, make sure the upper limit is below the fuel-cut RPM limiter. If it is above the limit you won't be able to use calibration mode properly.

## Gear Multipliers.

In order to determine what gear you're in, the ECU is constantly computing the ratio between wheel speed and RPM. From the factory, your ECU compared that ratio to a set of thresholds to determine what gear you're in. For rev-matching it needs to know the actual multiplier for each gear, rather than the thresholds between the gears.

So, select the "Rev Match Gear Multiplier" and "Gear Position" parameters, and make a log where you run through every gear.

Then use the values from that log to fill in the "Rev Match - Gear Multipliers" table in your ROM.

## Throttle Plate Angle - Coarse Tuning

Rev matching requires a table that tells the ECU how much to open the throttle to achieve a desired RPM. The values that are in this table are just a starting point - they worked for me, but they will probably need some adjustment to work for you.

First, make a data log with the engine speed and throttle plate target parameters... Begin the log by idling for a few seconds, and then slowly increase throttle until RPM rises to 7000 (or whatever maximum you want). Then use the values from that log to adjust the values in the Throttle Plate Angle table. You might want to do two or three logs like this, averaging the throttle plate values that you see around the RPM values you need.

## Throttle Plate Angle - Fine Tuning

The rev match code has a calibration mode to help you get the Throttle Plate Angle table just right. To enter calibration mode:

1. Flash a ROM that has the Enable Calibration Feedback switch **disabled**.
1. Warm up the engine. The software will not enable rev matching or calibration unless the coolant is at 160F / 71C or higher. The ECU only knows your water temperature, but you should make sure the oil is warm too, by driving for at least 5 more minutes after the coolant warms up.
1. Aim the car at something that won't move if you hit it - preferably a boulder larger than your car. If you screw this up, that should hurt you and your car, but nobody else and nobody else's car.
1. Put the car on jack stands. You're about to do something functionally equivalent to forcing your gas pedal down with a stick against the seat. You really, really don't want the car to go anywhere during this process.
1. In the logger, select the "Rev Match Target Downshift RPM" and "Rev Match Throttle Plate Target" parameters, and start the logger.
1. Make sure that rev matching is enabled, by holding the "cancel cruise control" switch for at least one second.
1. Release the cruise-cancel switch.
1. While the car is in neutral, hold the brake pedal (**firmly**) and the cruise-cancel switch for five seconds. The clutch pedal must NOT be pressed during this period.

You might notice the idle changing from whatever your normal idle speed is (by default, 750 RPM), to whatever the lowest value in the throttle plate angle table is (by default, 1000 RPM).

**To exit calibration mode:** Release the brake, press the clutch, or move the shifter out of neutral. Any one of those things will suffice. You don't have to do them all. RPM will drop back to your normal idle speed.

Again, hold the brake pedal firmly. It is rather unlikely that your car will leap forward, because it is in neutral, and on jack stands, and aimed at a boulder, but you're really screwed if it somehow goes into gear with the tires on the ground while it's in calibration mode. Seriously, don't fuck this up.

While in calibration mode, you can make small changes to the throttle opening angle by pressing the "accelerate/resume" and "set/coast" cruise-control switches. 

While in calibration mode, you can select a different RPM target by holding the "enable cruise" button while using the accel/coast switches. 

Get the car to maintain each of the RPM targets in the Throttle Plate Angle table for a couple seconds, then exit calibration mode.

Use the data in the log to update the Throttle Plate Angle table.

# Optional 

The default values in these tables will probably work well enough for most cars and drivers, but I'm sure there is room for improvement and/or for adjustments based on personal preferences.

## Delays

These are mostly matters of personal preference.
* Throttle Takeover Duration determines how long the rev-match feature will be active after the driver presses the clutch pedal. You can also look at this as "how long will I have to wait when I activate rev matching by accident?" (Note, that's "when" not "if" because rev matching is activated every time you press the brake and clutch pedals at the same time.)
* Acceleration-Downshift Grace Period determines how much time can elapse between tapping the cancel switch and pressing the clutch in the downshift-to-pass scenario.
* Hold to Enable and Hold to Calibrate are pretty self-explanatory.

## Braking Downshift Target Adjustment

I've found that rev-matching while braking is smoother if the target RPM is a bit lower than the mathematically ideal RPM for the current speed and the next gear. This is largely because the throttle opening that achieves the target RPM while coasting will also pull the car forward during the brief period in between when the clutch begins to engage and when the clutch switch changes state. So the car lurches as the clutch starts to engage (because the throttle is opened more than just a regular idle), and then lurches back once the clutch is completely released (because the throttle opening drops back to idle again).

To address that, the target adjustment table gives you a way to target a lower "match" RPM. You can configure it with different adjustments in different RPM ranges. As I write this, I'm using a 500 RPM difference at the low end, and a 200 RPM difference at the high end, but you should only consider this a starting point. I expect to find better values after additional experimentation.

Another benefit of this approach is that when the clutch begins to engage, and the RPM begins to increase, the feedback code will assist with engine-braking by closing the throttle further. 

This table could also be used to compensate for the integral-windup problem mentioned above in the section on feedback gain tuning. For example, if the feedback loop tends to overshoot by 200 RPM, you could reduce the target by another 200 RPM. However that assumes that you always shift with equal quickness, because the overshoot will taper off pretty quickly. I haven't really experimented with this yet, so I'm not sure how the pros and cons balance out. If you experiment with this, please post in the "Rev matching on downshift" thread in RomRaider's Subaru ECU Analysis forum.

## Flat-Foot Shifting RPM Adjustment

The rev match hack integrates with flat-foot-shifting. When FFS is active, it should target the right RPM for a relatively smooth upshift. I haven't tested this very much yet, but it seems to work. In the Fuel Cut table group, there is a Flat Foot Shifting table with fuel-cut and fuel-resume offsets. The cut and resume RPM will be calculated from the rev-matching RPM plus these offsets. 

The table description states that the cut offset must be positive and the resume offset must be negative, but that's not exactly accurate. The cut offset just has to be greater than the resume offset. I need to change the table description to be clearer about that.

# Advanced Tuning

Tuning this stuff is optional. Explaining how to tune it is hard.

## Feedback gains

To test these, use calibration mode as described above, but with three changes:
* Make sure that Enable Calibration Feedback is _enabled_.
* You should log the actual RPM, target RPM, and all three feedback parameters (proportional, integral, and derivative).
* The accel/coast switches will have no effect by themselves.
* The accel/coast switches will still change the RPM target if used with the enable switch.

Select different target RPM settings and watch how the engine behaves during the transitions.

Tuning PID loops is largely just a matter of trial and error. If the gains are too high, the throttle plate will overshoot and/or oscillate (opening and closing rapidly, as RPM rises and falls rapidly). Basically you want the gains to be as high as possible without oscillating. The relationships between the gains are also tricky. 

If you're not familiar with PID tuning, you should just increase or decrease all three by the same percentage, perhaps 5% or so.

What you see in the default configuration has worked well enough for my car, but I'm sure there is a lot of room for optimization. I do not consider myself an expert PID magician. 

At the time I'm writing this, I've decided to set the integral gain to zero. The problem with non-zero integral gain is that it will always overshoot the target RPM, and then slowly drop down to the target. That's just the nature of integral feedback. And I think that the target-RPM-to-throttle-angle table is already doing what the integral term would normally do.

If you want to try using the integral term, here's a place to start:

> Proportional = 0.002000
> Integral     = 0.000050
> Derivative   = 0.000002

I'm not saying this is a great place to stop, though. I came up with those gains by guessing, and then adjusting once. You'll notice some overshooting when you change the target RPM during calibration mode, but I drove with those gains for a while and the results were not bad. I think the zero-integral approach is a little more promising, but it is entirely possible that I just gave up too soon.

If you experiment with integral feedback, please share your findings in the "Rev matching on downshift" thread in RomRaider's Subaru ECU Analysis forum.

Some things to note about tuning feedback gains:

Higher gains will give faster, more accurate rev matching, and more aggressive throttle reduction as the clutch pedal is released.

If the gains are too high, the throttle plate and RPM will oscillate around the target value, rather than holding steady.

So basically you want to turn up the gain until it oscillates, and then turn it down until it stops oscillating. And then try different balances of the proportional, integral, and derivative gains.

