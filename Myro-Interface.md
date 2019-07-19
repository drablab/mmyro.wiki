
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

* ff


