
**Myro Interface**



**Motor methods**

* joystick_callback( path=_"/motors/joystick",_ args=_(float left motor, float right motor)_ )
* motor_callback( path=_"/motors/motors",_ args=_(float left motor, float right motor, float duration)_ )
* forward_callback( path=_"/motors/forward",_ args=_(float motors, float duration)_ )
* backward_callback( path=_"/motors/backward",_ args=_(float motors, float duration)_ )
* turnleft_callback( path=_"/motors/turnleft",_ args=_(float motors, float duration)_ )
* turnright_callback( path=_"/motors/turnright",_ args=_(float motors, float duration)_ )
* translate_callback( path=_"/motors/translate",_ args=_(float motors)_ )
* rotate_callback( path=_"/motors/rotate",_ args=_(float motors)_ )
* move_callback( path=_"/motors/move",_ args=_(float translate, float rotate)_ )
* moveto_callback( path=_"/motors/moveto",_ args=_(int x position in mm, int y position in mm)_ )
* moveby_callback( path=_"/motors/moveby",_ args=_(int x mm, int y mm)_ )
* turnto_callback( path=_"/motors/turnto",_ args=_(int angle, string "deg" or "rad")_ )
* turnby_callback( path=_"/motors/turnby",_ args=_(int angle, string "deg" or "rad")_ )
* arc_callback( path=_"/motors/arc",_ args=_(int degrees, int radius)_ ) **Currently not working**
* arcto_callback( path=_"/motors/arcto",_ args=_(int degrees, int radius)_ )
* arcby_callback( path=_"/motors/arcby",_ args=_(int degrees, int radius)_ )
* stop_callback( path=_"motors/stop",_ args=_None_ )


**Sensor Methods**

* light_callback( path=_"sensors/light",_ args=_None_ )
* ir_callback( path=_"sensors/ir",_ args=_None_ )
* line_callback( path=_"sensors/line",_ args=_None_ )
* stall_callback( path=_"sensors/stall",_ args=_None_ )
* allsensor_callback( path=_"sensors/all",_ args=_None_ )
* encoder_callback( path=_"sensors/encoders",_ args=_None_ )
* resetencoder_callback( path=_"sensors/resetencoders",_ args=_None_ )
* setposition_callback( path=_"sensors/setposition",_ args=_(int x position in mm, int y position in mm)_ )
* getposition_callback( path=_"sensors/getposition",_ args=_None_ )
* setangle_callback( path=_"sensors/setangle",_ args=_(int angle in degrees)_ )
* getangle_callback( path=_"sensors/getangle",_ args=_None_ )

**Miscellaneous Methods**

* battery_callback( path=_"/battery",_ args=_None_ )
* setname_callback( path=_"/setname",_ args=_string name_ )
* getname_callback( path=_"/getname",_ args=_None_ )
* picture_callback( path=_"/picture",_ args=_None_ )
* darkencamera_callback( path=_"/darkencamera",_ args=_int gain level_ )
* manualcamera_callback( path=_"/manualcamera",_ args=_int gain, int brightness, int exposure_ )
* autocamera_callback( path=_"/autocamera",_ args=_None_ )
* getvolume_callback( path=_"/getvolume",_ args=_None_ )
* setvolume_callback( path=_"/setvolume",_ args=_int volume_ )
* getinfo_callback( path=_"/info",_ args=_None_ )
* led_callback( path=_"/LED",_ args=_(string position, string "on/off"_ )
* beep2_callback( path=_"/beep2",_ args=_(int duration, int frequency 1, int frequency 2)_ )
* beep1_callback( path=_"/beep1",_ args=_(int duration, int frequency )_ )
* beep_callback( path=_"/beep",_ args=_None_ )


| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |







