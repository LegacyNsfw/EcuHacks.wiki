# Hooking Into The Stock Code

1. Find the RAM address of the "Target Throttle Plate Position" parameter.
1. Find the table that translates requested-torque values to throttle-plate-position values. 
1. Find the function that references this table. 
1. Find the function that calls the throttle-by-wire functions.
1. In my ROM, the throttle-by-wire functions are called from code that looks like this:

> mov.l   #GetRequestedTorque, r2 ; This looks up the requested torque, based
> jsr     @r2 ; GetRequestedTorque ; on the accelerator pedal angle.
> nop
> mov.l   #CopyRequestedTorque, r3
> jsr     @r3 ; CopyRequestedTorque
> nop
> mov.l   #PossCalculateCruiseControlTorqueOffset, r2
> jsr     @r2 ; PossCalculateCruiseControlTorqueOffset
> nop
> mov.l   #GetTargetThrottlePlatePosition, r3 ; This is the function that look up the target
> jsr     @r3 ; GetTargetThrottlePlatePosition ; throttle plate angle based on requested torque.
> nop
> mov.l   #CopyTargetThrottlePlatePosition, r2 ; This method is where the rev-matching code
> jsr     @r2 ; CopyTargetThrottlePlatePosition ; gets hooked in. Just change the JSR address.
> nop
> mov.l   #GetFilteredCopyOfTargetThrottlePlatePosition_2, r3
> jsr     @r3 ; GetFilteredCopyOfTargetThrottlePlatePosition_2

The CopyTargetThrottlePlatePosition function is extremely simple:

> CopyTargetThrottlePlatePosition: 
> mov.l   #E_Target_Throttle_Plate_PositionExt_E57, r3 ; This value comes directly from the throttle table lookup
> mov.l   #CopyOfTargetThrottlePlatePosition, r2 ; write (copy from DBW table lookup result)
> fmov.s  @r3, fr3
> rts
> fmov.s  fr3, @r2

All this does is copy the value that came from the lookup table into another location in memory. That other location is what gets used by the rest of the throttle-by-wire code. The rev-matching hack is integrated with the stock ROM by overwriting the address of the existing function, so that the JSR instruction points to the new rev-match function instead. 

When rev matching is not active, the new function copies the target throttle plate value into the CopyOf location. When rev-matching is active, the new function calculates a new throttle plate value, and copies that value instead.

(Of course there is a bunch more logic as well.)

# RAM Addresses