# Rev Matching Is Disabled By Default

This is mostly so that if you let someone else drive your race car, they won't be startled by the engine revving up if they happen to use the clutch and brake at the same time. For example, your significant other, an employee at a shop that's going to work on your car, etc.

It's also a way to prevent _you_ from being surprised by this feature. It has some surprising side-effects. They are not dangerous in and of themselves, but I don't know how you're going to react if you're surprised, so I want you to indicate your preparedness by going out of your way to enable it.

It's also a way to discourage you from using this feature all the time. **This is for track use only.**

It's also a way to remind you that you're handing control of your car's throttle to software that was written by some random guy you've never met, who you have very little reason to trust. While I've done what I can to keep this predictable and reliable and safe, there are inherent risks in that very idea. Be super careful with this. Always remember that if the engine revs up unexpectedly, all you have to do is hold the clutch pedal down and wait. The extra throttle will only last for one second (unless of course you change that - it's configurable).

To enable rev matching, press the "cancel cruise control" switch and hold it for one full second. I typically hold it for two seconds, just to be sure. There's no feedback to indicate when you've held it long enough, so you won't notice anything until you actually use it.

Rev matching is also disabled if you lug the engine. If RPM drops below 500, you'll need to re-enable it again. The intent was really to make sure that it is disabled every time you stop the engine, so that whoever _starts_ the engine will need to re-enable it again. Just keep this in mind if you accidentally stall the engine or lug it way down.

# Some Possibly-Surprising Side Effects

If you press the brake and clutch at the same time, the engine will rev up, for one second (you can adjust the duration). If you don't want rev matching, or if you weren't expecting it, _don't panic_. Just continue to hold the clutch pedal down, and after one second (or whatever time you configured), RPM will return to normal.

If you do release the clutch, the throttle will also return to normal (i.e. it will do whatever your right foot is telling it to do), however flywheel momentum will cause the car to lurch forward very briefly. You've got your other foot on the brake pedal, so use it if you need to. If you're in traffic, that lurch could be unsafe - another reason you shouldn't use this modification on public roads.

To avoid awkwardness, rev matching is disabled at speeds below 40 kph / 25 mph. You can change that too, but I don't recommend it. That feature is there for your safety and the safety of those around you. 

Again, if you use the clutch and brakes together, the rev-match code will assume that you're going to shift into the next-lower gear.

While that is a reasonable assumption, it's not perfect. Maybe you were just coasting down a hill and didn't want to speed up too much. Don't be surprised when the engine revs up. If you're not actually planning to shift into a lower gear, just continue holding the clutch pedal down as you wait for one second. RPM will drop back down to idle. Again: _Don't panic._

# Deceleration Rev Matching

If you really were braking and clutching with an intent to downshift, just proceed as you normally would, and enjoy the fact that the engine RPM will automatically increase to smooth the transition into the next gear. 

Move the shifter down one gear, release the clutch, and enjoy. 

Note that the ECU has no way of knowing whether you're skipping gears - you'll have to toe-heel in that case, because it will only try to match revs for one gear lower that whatever gear you were in when you pressed the clutch.

# Acceleration Rev Matching

Sometimes when you shift to a lower gear, it's because you want to go faster. Suppose you're cruising down the front straight, at 2500 RPM to let your brakes and engine cool off, and you come up behind a vehicle that's going significantly slower. If you simply stomp on the gas pedal, you'll accelerate, but only very slowly. So you'll want to downshift first.

Before you downshift, tap the cruise-cancel switch. There's no time requirement - you can just tap it for an instant. For the next two seconds (or whatever period you configure), simply pressing the clutch pedal will engage the downshift rev-matching - no brake pedal necessary. Press the clutch, revs increase, shift to the lower gear, release the clutch, and enjoy the smooth engagement. Then stomp on the gas and pass the slower vehicle. 

There's no way to tell the ECU that you want to drop two gears at once (e.g. 5th to 3rd), so for that you'll need to repeat the whole process twice (shift from 5th to 4th, release the clutch so that the ECU will understand that you're in 4th now, and then tap the cruise-cancel switch again before you shift from 4th to 3rd). Or just do it the old-fashioned way with your toe and heel.
