Welcome to the Trashbot wiki!

Trashbot is my first attempt at building something using Arduino compatible microprocessors. 

Why Trashbot? It's made of trash: an old kimchi bucket and a cardboard box for a body, a takeaway container for a head and some bits and pieces holding it all together.

What does it do? At the moment it demonstrates most of its functionality:
* listens for a tone within a range of frequencies
* when it hears a tone, "looks" around using distance (ping) sensors
* plans a move, then executes the move

Control is done by 3 separate microprocessors:
### Spine: 
Located in the base of the unit, the spine is a microprocessor that uses the raw values from a 6 DOF gyroscope/accelerometer and PIDs for balance and direction. While the trashbot has 3 wheels it is deliberately balanced precariously so that it rests on its third wheel, but requires active balancing when moving. 

The Spine receives commands from the brain through the serial interface, which are coded in a single byte. The first 5 bits provide the value of the command (X) and the last three bits tell the nature of the command among: Stop, Go at speed X, set a leftward heading of X degrees, set a rightward heading of X degrees, rotate in place left X degrees, rotate in place right X degrees. The Spine continually reports its status, including its balance and whether it is executing commands, to the brain through the serial port.

Additionally, the spine is connected to a IR receiver, which is not currently in use, but could send IR control data to the brain through its status updates.

### Ears:
A separate microprocessor that receives analog input from a pair of electret microphones. At the moment it captures about 20ms of sound and analyzes the frequency. The library also includes some crude cross correlation an amplitude difference calculation, which I was hoping would be able to calculate the location of the sound source, but this has been unreliable. When the ears detect a pitch within a specified range, it transmits via I2C to the brain.

The Ears also control a multicolor, simple LED display. The LED library has embedded in it various patterns for fading and flashing the LEDs. The pattern is set by the brain through the I2C interface.

### Brain:
A third microprocessor to coordinate sensory info, plan motion, and command the other two. The brain directly controls a servo, which turns the head and the two ping (distance) sensors located on the head. When the Ears alert the brain that a sound has been detected, the brain will rotate the head and take distance readings to decide on the "best" path to take (including some randomness). It then proceeds with organizing the base through rotations, setting a heading and executing the motion. Status is sent to the ears when appropriate to select the pattern for the LED display.