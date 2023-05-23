# Big Bang Deployment 
- All at once
- Traditional method
- Downtime required
- Used for big upgrades or installations
- The full system runs after on same version - no split or partial testing
- All-In method - either works or fails

# Rolling Deployment
- Upgrade only just part of the application - not everything at once
- Ensure that some part of Application is still working and no downtime needed
- Its possible to test the application even before everything is on new version

# Blue-Green Deployment
- 2 sets of application - blue and green
- only one is used for appliation
- another is upgrade and full stack is switched or marked as production
- rollback option possible if new version fails
- most costly as 2 environments are needed

# Canary
- like rolout but there is testing involved 
- canary servers are upgraded and small percent of traffic goes to that node
- if all good more and more is upgraded
- 