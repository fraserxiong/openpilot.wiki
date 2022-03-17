## Current working fix
You can install the following branch to solve the issue: <br/>
* Based off shane's SA-master
> * ```git clone --branch SDSU-fix_SA-master-0.8.13 https://github.com/fraserxiong/openpilot.git``` 
> * ```https://installer.comma.ai/fraserxiong/SDSU-fix_SA-master-0.8.13```

## Cause of the issue
On Nov 5th, 2021, there was a commit that deleted the line of
```frame_fingerprint = 100  # 1s```
Which cause EON to start controlling without realizing SDSU exist

## Current fix
The current fix is to add the deleted line back so that EON can wait for 1s before controlling starts.

## Future of the fix 
From 0.8.14 onward, the line will add back to openpilot, and you can discard the SDSU-fix branch.