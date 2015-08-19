## Installation:

### Using VirtualBox:
---
Install VirtualBox either on Mac or Windows using the provided installers.
(For installation on any other OS including Linux see the virtualbox page for your distribution)

#### Using a vanilla Ubuntu image (Or: How to prepare the course work image)
* How to start from scratch [guide](AgentScape-Rover-Virtual-Machine-Guide)


#### Using the Bath 

Unzip the provided [image](http://vdi-downloads.dynalias.net/VMs/Ubuntu/14.04/VirtualBox_Ubuntu-14.04.1-amd64-desktop_VDI-%5bVirtualBoxImages.com%5d.rar) (size roughly 10GB)
Open VirtualBox and then open the image (or double click the vbox file)
You now have root access to a Ubuntu 14.04 image containing all required packages
AgentScape is already in `~/agentscape`
Your username is adminuser and your password is the same (adminuser)
You can find the rover code in your home.
If you want another text editor you can install eclipse or sublime or intellij ide to develop your code


### Without VirtualBox:
---
This zip file contains the starter code for the rovers coursework.

First, install Agentscape 2 Milestone 2.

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


## Running AgentScape and the Rover Code:
---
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