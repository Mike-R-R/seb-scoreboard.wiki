# How do I get set up?

1. To begin you will need to install Raspbian on you Raspberry Pi. I would highly recommend using Raspbian Lite if 
   you plan to do more with the matrix and are familiar enough with linux that you can work comfortably from the 
   terminal. If that does not describe you a Raspbian installation with GUI will work since the scoreboard is not 
   particularly taxing on the Pi. Once you have Raspbian up and running on the Pi you want to install g++, make, git,
   and ncurses. To do this open a terminal and run the commands `sudo apt-get install g++`, `sudo apt-get install make`,
   `sudo apt-get install git`, and finally `sudo apt-get install libncurses5-dev libncursesw5-dev`.
   
2. The next step is to setup the Raspberry Pi Bonnet/Hat. Follow [these](https://learn.adafruit.com/adafruit-rgb-matrix-bonnet-for-raspberry-pi/)
    instructions provided by Adafruit to setup the hardware and install the rpi-rgb-led-matrix matrix. I have my library installed in my home 
    directory which you can get to by running the command `cd ~` in a terminal or simply opening a terminal which will typically open in your
    home directory. When connecting the power from the LED Matrix to the Bonnet/Hat be sure to double check that the wire colors actually
    correlate to the correct terminals. The LED board I received came with a power cord that was incorrectly assembled resulting in flipped 
    colors where black was positive and red was negative for the matrix. If you connect the power backwards you can damage your Matrix.

3. The final step is to copy and build the seb-scoreboard repository. I have the project setup to run from my documents folder. To get to
    the documents folder open a terminal and run the command `cd Documents`. Once in the documents folder run the command 
    `git clone https://github.com/Mike-R-R/seb-scoreboard.git`. This will pull a clone of the repository to your local documents folder.
    We will then need to move into the new seb-scoreboard folder using the command `cd seb-scoreboard`. Finally, run the command `make`
    to build the program and then `make run` to run the LED scoreboard program and confirm everything is working correctly.
    
* Note: If you chose to install the rpi-rgb-led-matrix library in another location you will need to modify the line 
   `RGB_LIB_DISTRIBUTION=~/rpi-rgb-led-matrix` in the makefile to point to the location where the library was installed.


# How do I automatically run the scoreboard program when the Pi is powered on?

1. Set up the Raspberry Pi to boot to desktop. Run the command `sudo raspi-config` and under boot options choose either boot to desktop or boot 
to terminal.

2. Open the .bashrc using the command `sudo nano /home/pi/.bashrc`. At the bottom of this file add the command 
`(cd ~/Documents/Snooker-Scoreboard && make run)`. Alternatively, you can use the -C option with make such as `make run -C ~/Documents/Snooker-Scoreboard`
if that is your preference. If you have your Snooker-Scoreboard repo in a different path you will need to modify the command with your path. In nano 
press `ctrl+o` to save the file and `ctrl+x` to exit back to the terminal.

3. Run the command `sudo reboot` to reboot the Pi and verify that the scoreboard program runs upon boot.