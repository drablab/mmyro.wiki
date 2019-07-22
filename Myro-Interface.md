**Motor methods**

| Usage | Description |
| - | - |
| joystick_callback( path=_"/motors/joystick",_ args=_(float left motor, float right motor)_ ) | Takes two floats between -1 and 1 for left and right motor power, where negative values power the motors in reverse |
| motor_callback( path=_"/motors/motors",_ args=_(float left motor, float right motor, float duration)_ ) | Takes the same input as joystick_callback, but with an added float for duration **Currently inactive **|
| forward_callback( path=_"/motors/forward",_ args=_(float motors, float duration)_ ) | Takes one float between -1 and 1 for motor power, where negative values power the motors in reverse, and one float for duration |
| backward_callback( path=_"/motors/backward",_ args=_(float motors, float duration)_ ) | Takes one float between -1 and 1 for motor power, where positive values power the motors in reverse, and one for duration |
| turnleft_callback( path=_"/motors/turnleft",_ args=_(float motors, float duration)_ ) | Takes one float between -1 and 1 for motor power, where positive values turn the robot to the left |
| turnright_callback( path=_"/motors/turnright",_ args=_(float motors, float duration)_ ) | Takes one float between -1 and 1 for motor power, where positive values turn the robot to the right |
| translate_callback( path=_"/motors/translate",_ args=_(float motors)_ ) | Takes one float between -1 and 1 for motor power, where negative values power the motors in reverse |
| rotate_callback( path=_"/motors/rotate",_ args=_(float motors)_ ) | Takes one float between -1 and 1 for motor power, where positive values rotate the robot to the left |
| move_callback( path=_"/motors/move",_ args=_(float translate, float rotate)_ ) | Takes one float between -1 and 1 for translational motor power, where negative values power the motors in reverse, and one float between -1 and 1 for rotational motor power, where positive values rotate the robot to the left |
| moveto_callback( path=_"/motors/moveto",_ args=_(int x position in mm, int y position in mm)_ ) | Moves the robot to the specified x,y global coordinates |
| moveby_callback( path=_"/motors/moveby",_ args=_(int x mm, int y mm)_ ) | Moves the robot by the specified x,y amount in the global coordinate system |
| turnto_callback( path=_"/motors/turnto",_ args=_(int angle, string "deg" or "rad")_ ) | Turns the robot to the specified angle, in degrees or radians |
| turnby_callback( path=_"/motors/turnby",_ args=_(int angle, string "deg" or "rad")_ ) | Turns the robot by the specified degree or radian amount |
| arc_callback( path=_"/motors/arc",_ args=_(int degrees, int radius)_ ) | Moves the robot the specified degree amount along an arc with a radius given in the second argument **Currently inactive** |
| arcto_callback( path=_"/motors/arcto",_ args=_(int degrees, int radius)_ ) | Moves the robot to the specified angle along an arc with a radius given in the second argument |
* arcby_callback( path=_"/motors/arcby",_ args=_(int degrees, int radius)_ ) | Moves the robot the specified degree amount along an arc with a radius specified in the second argument |
| stop_callback( path=_"motors/stop",_ args=_None_ ) | Stop motors | 



**Sensor Methods**

| Usage | Description |
| - | - |
| light_callback( path=_"sensors/light",_ args=_None_ ) | Returns Scribbler light sensor output to “/light” |
| ir_callback( path=_"sensors/ir",_ args=_None_ ) | Returns Scribbler infrared sensor output to “/ir”: 0 if no object detected, 1 if object detected |
| line_callback( path=_"sensors/line",_ args=_None_ ) | Returns Scribbler line sensor output to “/line”: 0 if no line detected, 1 if line detected |
| stall_callback( path=_"sensors/stall",_ args=_None_ ) | Returns Scribbler motor stall sensor output to “/stall”: 0 if no stall detected, 1 if stall detected |
| allsensor_callback( path=_"sensors/all",_ args=_None_ ) | Returns all sense output at once to “/allsensors” |
| encoder_callback( path=_"sensors/encoders",_ args=_None_ ) | Returns encoder values to “/encoders” |
| resetencoder_callback( path=_"sensors/resetencoders",_ args=_None_ ) | Resets encoder values |
| setposition_callback( path=_"sensors/setposition",_ args=_(int x position in mm, int y position in mm)_ ) | Sets the robot’s position in the global coordinate system to the x,y coordinates specified |
| getposition_callback( path=_"sensors/getposition",_ args=_None_ ) | Returns the robot’s position in the global coordinate system to “/position” |
| setangle_callback( path=_"sensors/setangle",_ args=_(int angle in degrees)_ ) | Sets the robot’s angle to the angle specified |
| getangle_callback( path=_"sensors/getangle",_ args=_None_ ) | Returns the robot’s current angle to “/angle” |



**Miscellaneous Methods**

| Usage | Description |
| - | - |
| battery_callback( path=_"/battery",_ args=_None_ ) | Returns battery level to “/battery” |
| setname_callback( path=_"/setname",_ args=_string name_ ) | Sets Scribbler name to the given string |
| getname_callback( path=_"/getname",_ args=_None_ ) | Returns current Scribbler name to “/name” |
| getpassword_callback( path=_"/getpassword”,_ args=_None_ ) | Returns current Scribbler password to “/password”|
| picture_callback( path=_"/picture",_ args=_None_ ) | Takes picture, returns picture in the following way: first, a message to “/pictsize” containing the size in pixels of the image. Next, a series of messages sent in an alternating fashion to the paths “/pixels1”, “/pixels2”, and “pixels3”, each representing two columns of pixel information. The pixel information is stored in the messages simply as unformatted integers, but every six integers represents an x,y pixel coordinate followed by ARGB values. Each message begins with an index, to assist in keeping track of the messages. Finally, an empty message to “/pictdone” signaling that the entire image has been sent. |
| darkencamera_callback( path=_"/darkencamera",_ args=_int gain level_ ) | Turn off the camera’s auto exposure and auto gain, and specify the gain from 0 to 63 |
| manualcamera_callback( path=_"/manualcamera",_ args=_int gain, int brightness, int exposure_ ) | Turn off the camera’s auto exposure, auto gain, and auto white balance; and specify the gain (0-63), brightness (0-255), and exposure (0-255)|
| autocamera_callback( path=_"/autocamera",_ args=_None_ ) | Turn on auto gain, auto exposure, and auto white balance |
| getvolume_callback( path=_"/getvolume",_ args=_None_ ) | Return the volume of the Scribbler to “/volume”
| setvolume_callback( path=_"/setvolume",_ args=_int volume_ ) | Set the volume of the Scribbler to an integer between 0 and 100 |
| getinfo_callback( path=_"/info",_ args=_None_ ) | Return information about the robot to “/info”
| led_callback( path=_"/LED",_ args=_(string position, string "on/off"_ ) | Turn on or turn off the LED in the specified position |
| beep2_callback( path=_"/beep2",_ args=_(int duration, int frequency 1, int frequency 2)_ ) | Beep two frequencies at once, for the specified duration |
| beep1_callback( path=_"/beep1",_ args=_(int duration, int frequency )_ ) | Beep one frequency for the specified duration |
| beep_callback( path=_"/beep",_ args=_None_ ) | Beep a random frequency |