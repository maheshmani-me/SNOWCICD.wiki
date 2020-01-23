# Introduction
Inspired by [Boris Moers](https://github.com/bmoers) I created my own version. This implementation helps to trigger the ATF, push the code to GIT and finally send the updateset to target instance for preview.

# Why Github for ServiceNow?
Why not? We use github for all the projects except ServiceNow, we cannot miss github from the CICD life cycle. 

# How this works?
I tried to make it as simple as possible. 
1. Run ATF
2. Push the code to github
3. Push the updateset to target instance[to preview. does not commit]





This requires https://github.com/maheshmani-me/SNOWCICD-TargetInstance to be installed in target instance.

