# Infrastructure Testing
- Validate reachability from remote (multiple locations)
- See if FW is all good
- Test multiple protocols like ICMP, TCP, UDP (all which should be accessible)
- Check if port is listenning on server - remotely like nmap
- If more devices are included, test/compare if required changes are there

# Systems Testing
- Validations from Operating System Level
- Port check
- Resources check  - cpu, memory, networking, socket created
- Application check, processes, ...
- Call the application from local server to see if local reachability is there

- Docker may have a little different system tests like, check container running, number of restarts, uptime, status, volumes mounted
- We can create a special container for testing connectivty and call curl from there regularly (in network testing)

# Application Testing
## Smoke testing
- first test
- ensure that application running fine
- just to see the build was fine and we can run it
- do some basic error check in logs, exceptions, if it stays up or restarting

## Functional Regresion Testing
- Test more functions of the applications
- Longer and searching for bugs when application is running 
- Checks based on functionalities added

## End-to-End testing
- Testing full application
- Create transactions, see if it can communicate with DB and backend
- Check 3rd party integrations
- See if application layer monitoring (AppDynamics) are reporting issues
- Simulate user behaviour
- Selenium Webdriver can emulate user activity