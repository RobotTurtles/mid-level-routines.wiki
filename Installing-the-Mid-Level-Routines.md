# Installing the "mid-level-routines"
These are the routines that cause the turtle to "go". Included here are all "turtle specific" code and libraries.

## Clone the repository
1. Clone the mid-level-routines library: git clone https://github.com/RobotTurtles/mid-level-routines.git

## Configuring the Hardware
For this step, you'll need a screw driver that can fit your servos, as well as the basic robot parts (no webcam needed yet)

1. cd into the "mid-level-routines" folder
1. Execute the "Robot Config" python script, "python RobotConfig.py"
1. Ideally "nothing should happen", ie the motors are fully calibrated. To verify, adjust a servo slightly to force the motor to start moving. 
1. If the motor(s) is moving, you want to adjust the motor until neither motor is moving at all

## Create a "log" directory
This is where the "turtle thoughts" will go

1. `cd ~`
1. `mkdir logs`

## Setting up the initial "boot file"
Now that you have all the basics in place, we need to tell the turtle what file to launch on boot. We do this by editing the cron.tab (This is unix's utility for running automated jobs)

1. Edit the crontab
    
    sudo crontab -e

Note: If it asks you for an editor, go ahead and choose "2. /bin/nano"

1. Add the following line

    @reboot sh /home/pi/Launcher.sh >/home/pi/logs/cronlog 2>&1

1. Create a file "Launcher.sh", to the raspberry pi home directory: 

    cd ~  
    nano Launcher.sh  

1. Add the following:   
     \#!/bin/sh   
     cd /home/pi/mid-level-routines   
     sudo python TurnToFace.py      

1. Make the file executable: 

    chmod +x Launcher.sh

= Turtle is ready to go!
Congratulations! Your turtle should now be ready to go!