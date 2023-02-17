## Current working fix
You can install the following branch to solve the issue: <br/>
* Based off shane's SA-master
> * ```git clone --branch SDSU-813STBL https://github.com/fraserxiong/openpilot.git``` 
> * ```https://installer.comma.ai/fraserxiong/SDSU-813STBL```

## Cause of the issue
On Nov 5th, 2021, there was a commit that deleted the line of
```frame_fingerprint = 100  # 1s```
Which cause EON to start controlling without realizing SDSU exist

## Current fix
The current fix is to add the deleted line back so that EON can wait for 1s before controlling starts.

## Future of the fix 
Comma has not added the fix yet.