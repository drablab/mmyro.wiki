**Motor methods**

| Path | Args | Description |
| - | - | - |
| _/motors/joystick_ | _float left motor, float right motor_ | Takes two floats between -1 and 1 for left and right motor power, where negative values power the motors in reverse |
| _/motors/motors_ | _float left motor, float right motor, float duration_ | Takes the same input as joystick_callback, but with an added float for duration **Currently inactive** |
| _/motors/forward_ | _float motors, float duration_ | Takes one float between -1 and 1 for motor power, where negative values power the motors in reverse, and one float for duration |
| _/motors/backward_ | _float motors, float duration_ | Takes one float between -1 and 1 for motor power, where positive values power the motors in reverse, and one for duration |
| _/motors/turnleft_ | _float motors, float duration_ | Takes one float between -1 and 1 for motor power, where positive values turn the robot to the left |
| _/motors/turnright_ | _float motors, float duration_ | Takes one float between -1 and 1 for motor power, where positive values turn the robot to the right |
| _/motors/translate_ | _float motors_ | Takes one float between -1 and 1 for motor power, where negative values power the motors in reverse |
| _/motors/rotate_ | _float motors_ | Takes one float between -1 and 1 for motor power, where positive values rotate the robot to the left |
| _/motors/move_ | _float translate, float rotate_ | Takes one float between -1 and 1 for translational motor power, where negative values power the motors in reverse, and one float between -1 and 1 for rotational motor power, where positive values rotate the robot to the left |
| _/motors/moveto_ | _int x position in mm, int y position in mm_ | Moves the robot to the specified x,y global coordinates |
| _/motors/moveby_ | _int x mm, int y mm_ | Moves the robot by the specified x,y amount in the global coordinate system |
| _/motors/turnto_ | _int angle, string "deg" or "rad”_ | Turns the robot to the specified angle, in degrees or radians |
| _/motors/turnby_ | _int angle, string "deg" or "rad”_ | Turns the robot by the specified degree or radian amount |
| _/motors/arc_ | _int degrees, int radius_ | Moves the robot the specified degree amount along an arc with a radius given in the second argument **Currently inactive** |
| _/motors/arcto_ | _int degrees, int radius_ | Moves the robot to the specified angle along an arc with a radius given in the second argument |
| _/motors/arcby_ | _int degrees, int radius_ | Moves the robot the specified degree amount along an arc with a radius specified in the second argument |
| _/motors/stop_ | _None_ | Stop motors | 



**Sensor Methods**

| Path | Args | Description |
| - | - | - |
| _/sensors/light_ | _None_ | Returns Scribbler light sensor output to “/light” |
| _/sensors/ir_ | _None_ | Returns Scribbler infrared sensor output to “/ir”: 0 if no object detected, 1 if object detected |
| _/sensors/line_ | _None_ | Returns Scribbler line sensor output to “/line”: 0 if no line detected, 1 if line detected |
| _/sensors/stall_ | _None_ | Returns Scribbler motor stall sensor output to “/stall”: 0 if no stall detected, 1 if stall detected |
| _/sensors/all_ | _None_ | Returns all sense output at once to “/allsensors” |
| _/sensors/encoders_ | _None_ | Returns encoder values to “/encoders” |
| _/sensors/resetencoders_ | _None_ | Resets encoder values |
| _/sensors/setposition_ | int x position in mm, int y position in mm_ | Sets the robot’s position in the global coordinate system to the x,y coordinates specified |
| _/sensors/getposition_ | _None_ | Returns the robot’s position in the global coordinate system to “/position” |
| _/sensors/setangle_ | _int angle in degrees_ | Sets the robot’s angle to the angle specified |
| _/sensors/getangle_ | _None_ | Returns the robot’s current angle to “/angle” |



**Miscellaneous Methods**

| Path | Args | Description |
| - | - | - |
| _/setIP_ | string local ip, string local port | Sets IP address to which server will send OSC (default is "localhost", "7000") |
| _/battery_ | _None_ | Returns battery level to “/battery” |
| _/setname_ | _string name_ | Sets Scribbler name to the given string |
| _/getname_ | _None_ | Returns current Scribbler name to “/name” |
| _/getpassword_ | _None_ | Returns current Scribbler password to “/password”|
| _/picture_ | _None_ | Takes picture, returns picture in the following way: first, a message to “/pictsize” containing the size in pixels of the image. Next, a series of messages sent in an alternating fashion to the paths “/pixels1”, “/pixels2”, and “pixels3”, each representing two columns of pixel information. The pixel information is stored in the messages simply as unformatted integers, but every six integers represents an x,y pixel coordinate followed by ARGB values. Each message begins with an index, to assist in keeping track of the messages. Finally, an empty message to “/pictdone” signaling that the entire image has been sent. |
| _/darkencamera_ | _int gain level_ | Turn off the camera’s auto exposure and auto gain, and specify the gain from 0 to 63 |
| _/manualcamera_ | _int gain, int brightness, int exposure_ | Turn off the camera’s auto exposure, auto gain, and auto white balance; and specify the gain (0-63), brightness (0-255), and exposure (0-255)|
| _/autocamera_ | _None_ | Turn on auto gain, auto exposure, and auto white balance |
| _/getvolume_ | _None_ | Return the volume of the Scribbler to “/volume”
| _/setvolume_ | _int volume_ | Set the volume of the Scribbler to an integer between 0 and 100 |
| _/info_ | _None_ | Return information about the robot to “/info”
| _/LED_ | _string position, string "on/off"_ | Turn on or turn off the LED in the specified position |
| _/beep2_ | _int duration, int frequency 1, int frequency 2_ | Beep two frequencies at once, for the specified duration |
| _/beep1_ | _int duration, int frequency_ | Beep one frequency for the specified duration |
| _/beep_ | _None_ | Beep a random frequency |