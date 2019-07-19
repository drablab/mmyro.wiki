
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
* moveby_callback( path=_"/motors/moveto",_ args=_(int x mm, int y mm)_ )


