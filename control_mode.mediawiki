== Switching hardware control modes ==

If you need to switch control modes in hardware, e.g. if your robot has onboard control hardware on which you must first switch control mode from position_mode to torque_mode, you can do this using a custom controller. 

At the level of the robot implementation, your robot would implement:
* a standard interface for effort control
* a standard interface for velocity control
* a custom interface for switching mode (this would simply be a function call in your robot class like: void switch(int mode)

At the controller level, you'd use:
* standard controllers on the effort interface
* standard controllers on the velocity interface
* a custom controller to go into effort mode
* a custom controller to go into velocity mode

So, imagine you have the effort_mode_controller running, together with the effort_position_controller. Now, you want to go into velocity mode. All you have to do is ask the controller manager to do an atomic
switch with these parameters:
stop_controllers(effort_mode_controller, effort_position_controller)
and start_controllers(velocity_mode_controller,
velocity_position_controller)

