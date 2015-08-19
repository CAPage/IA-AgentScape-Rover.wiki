## Installation:

### Using VirtualBox:
---
Install VirtualBox either on Mac or Windows using the provided installers.
(For installation on any other OS including Linux see the virtualbox page for your distribution)

#### Using a vanilla Ubuntu image (Or: How to prepare the course work image)
* How to start from scratch [guide](AgentScape-Rover-Virtual-Machine-Guide)


#### Using the Bath Image
* How to start with the Bath provided image [guide](AgentScape-Rover-Bath-Guide)

If you want another text editor you can install Eclipse or sublime or IntelliJ to develop your code however the project was developed and tested with IntelliJ and Eclipse

### Setting up the rover without a virtual image:
---
* If you want to do the "**everything-yourself-without-the-virtual-machine-[guide](AgentScape-Rover-Linux-Windows-Mac-Configuration)**", a general guide for setting up an agentscape environment. Be aware that it is relatively high-level and you need to know what you are doing.



## Running AgentScape and the Rover Code:
---

Then, edit each of the for pom.xml files
```
rover/pom.xml
rover.shared/pom.xml
rover.service/pom.xml
rover.monitor/pom.xml
```

and change the line
`<org.iids.aos.install.path>${user.home}/agents-coursework/agentscape</org.iids.aos.install.path>`
to point to wherever you installed agentscape.

Then use maven to `mvn install` to compile the code for each of those four projects. 
This will automatically install the jar files into the appropriate places in your agentscape directory.  
Agents will go in `agents/`, the service will go in `services/` etc.  
You probably need to compile shared first, then service, and then the monitor and rover agents.

You should base your rover agent on the TestRover.  If you change the name of the class you will need to edit the pom.xml.

Currently there is only one default scenario available, and the monitor agent just outputs status of the rovers to the console.  
There will be a GUI monitor agent soon, and this will allow you to select different scenarios.

==========

## More HELP?
---

Ask on moodle or during tutorials!!!!