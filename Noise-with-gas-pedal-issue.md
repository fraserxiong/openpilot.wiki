### Known affected community member: 
snowwolf3388, tape, kwong, Aragon, yitzchok, dude_himself, anthony.flores, solrcp1234, m.locoteta, TylerG

### Known affected car model: 
The issue seems not car specific, but we have seen many Hondas with the same issue. 
So far, it has been confirmed in Odyssey, Ridgeline, and Pilot.
It is also possible that Honda is the most common car brand to use a comma pedal. 

### Issue:
OP disengages randomly, or OP disengages immediately after enable.


### Current fix:
Code change on panda safety, increase `HONDA_GAS_INTERCEPTOR_THRESHOLD` from `344` to `15000`.

Code change on honda carstate, increase `self.user_gas_pressed = self.user_gas >` from `0` to `20`.

If you want to try the current fix, you can use this fork based off of Kegman’s ```git clone --branch 2020Odyssey-withpedal https://github.com/fraserxiong/openpilot.git```

Or this fork based off of Stock release2 ```git clone --branch Pedal-fix_release2 https://github.com/fraserxiong/openpilot.git```

### Future fix:
The signal noise from the gas pedal is unpredictable, so implementing a noise filter will be the best fix.


### Fix implementation:
N/A


### Other:
If it is possible, I suggest community members to get a new OEM (Honda) gas pedal and change the gas pedal to confirm that their gas pedal is malfunctioning.
This issue won't affect the car without OP because the ECU will not react to a small spike, because it has a noise filter.