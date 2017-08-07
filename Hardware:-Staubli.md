## Overview
The Staubli arm is the lab's most powerful and least developed platform. Please do not use unless you are working with Carl Moser or Connor Novak

## Instructions
1. `ABORT`
2. `DISABLE DRY.RUN`
3. `ENABLE POWER`

## Statistics
IP Address: 192.168.100.1 <br/>

## Problems
- Maybe pendant is broken? Pendant doesn't activate when arm turns on.
- Need to plug into the RS232 ports on both the controller box and the AWCII controller. For that, we need female-female adapters for RS-232. ![Pin Diagram for F->F RS232 connector](https://sc01.alicdn.com/kf/HTB1.OYuFVXXXXcaXVXXq6xXFXXXU/200314698/HTB1.OYuFVXXXXcaXVXXq6xXFXXXU.jpg)

## Commands
-`wh`: Shows current joint positions
-`DO ENABLE POWER`: Enables power to be supplied to the robot
-`DO DRIVE <joint> <degrees of motion> <percentage of speed>` Note: 
-`ESTOP`: Estops the robot
## Steps
- Flipped DIP switches on AWCII to ON-OFF-ON-ON (see Forum discussion link, 11/17/15 message)
  - Results: Upon booting up and following startup basics in Github MITERS documentation then watching RS-232 Port on AWCII controller, received lots of calibration messages
- Moved scribe marks to be lined up for joints 1-4 (could not move joints 5 or 6) per request from calibration messages
- Replied `No` to question about whether scribe marks were lined up
  - Received error regarding teach pendant. It is probably fucked.
- Replied `Yes` scribe mark question
  - Got warning of illegal digital signal; then `program completed` message
- Trying to use RS-232 port on controller box to talk to it

## Software
- **CoolTerm**: Serial port interfacing software ([link](http://freeware.the-meiers.org/))
## Links
- Manual Control Pendant Manual ([link](http://www.engr.colostate.edu/me/facil/ramlab/adept/mcpug.pdf))
- London Hackspace Staubli Documentation ([link](https://wiki.london.hackspace.org.uk/view/Equipment/Staubli))
- Staubli Start/Stop Documentation ([link](https://wiki.london.hackspace.org.uk/w/images/a/a1/StaubliStartStop.pdf))
- Some MIT stuff ([link](https://github.com/brucebot/VAL3Socket))
- Forum discussion btw. London Hackspace & UMassLowell ([link](https://groups.google.com/forum/#!topic/london-hack-space-robotics/dxBy8_i0I_Y))
- Github MITERS documentation ([link](https://github.com/miters/gdmux))
- Full V+ Language Manual for Staubli ([link](http://www1.adept.com/main/KE/DATA/Archived/FALL_97/ENGLISH/V_LRG.PDF))

*This Github Wiki page under construction* <br/>
*Connor Novak last edited 17/08/06* <br/>