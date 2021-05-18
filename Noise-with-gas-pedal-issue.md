### Known affected community member: 
snowwolf3388, tape

### Issue:
OP disengages randomly or OP disengages immediately after enable.

### Current fix:
Code change on panda safety, increase `HONDA_GAS_INTERCEPTOR_THRESHOLD` from `344` to `15000`.
Code change on honda carstate, increase `self.user_gas_pressed = self.user_gas >` from `0` to `20`.

### Future fix:
The signal noise from the gas pedal is unpredictable, so implement a noise filter will be the best fix.

### Fix implementation:
N/A

### Other:
If it is possible, I suggest community members get a new gas pedal and change the gas pedal to confirm that their gas pedal is malfunctioning.
This issue won't affect the car without OP because ECU will not react to a small spike which in a way is a noise filter.