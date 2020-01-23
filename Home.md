# Introduction
Inspired by [Boris Moers](https://github.com/bmoers) I created my own version(actually started to simplify as much as possible :) ). This implementation helps to trigger the ATF, push the code to GIT and finally send the updateset to target instance for preview.

# Why Github for ServiceNow?
Why not? We use github for all the projects except ServiceNow, we cannot miss github from the CICD life cycle. 

# How this works?
Created a UI action on Update Set form. This is the trigger point. 
1. Run ATF
2. Push the code to github
3. Push the updateset to target instance and completes the preview[does not commit].

# Running ATF
* We are running the Chrome browser on windows on a scheduled task with the Chrome startup page as Scheduled Client Test Runner page for both dev and qa. 
*  This process will kick start the scheduled suites.
* Once all test passed, moves to next stage.




This requires https://github.com/maheshmani-me/SNOWCICD-TargetInstance to be installed in the target instance.

