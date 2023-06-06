### Environment configurations - env_xDOF_config_IDx.json
```
env_type: 0 for rotational task, 1 for translation task

camera_id: Camera port id, run ffplay /dev/video0 to check ID
blindable: Can camera be blinded by gripper, 0: no, 1: yes
observation_type: How gripper observe the gripper and world (aka get its states) 0: servo, 1: aruco, 2: servo & aruco, 3: image(TBC)
action_type: type of gripper control "velocity" or "position"
    
goal_selection_method: 0: fixed goal position, 1: relative to current position

marker_size: size of aruco marker in mm
noise_tolerance: difference between actual position and observed position

camera_matrix: "/home/anyone/workspace/Gripper-Code/scripts/config_examples/camera_distortion.txt",
camera_distortion: "/home/anyone/workspace/Gripper-Code/scripts/config_examples/camera_distortion.txt"
```

### Gripper configurations - gripper_xDOF_config_IDx.json
```
"gripper_type": 0: U2D2, 1: Arduino
"gripper_id": Can be defined to whatever number, make sure all gripper ids are different
"device_name": this can be checked in dynamixel wizard e.g. "/dev/ttyUSB1"
"baudrate": servo communication baudrate

"torque_limit": max torque for each servo, should be around 200 for safety
"speed_limit":  max speed limit for each servo, should be around 200 for low torque object

"velocity_min": min moving speed during velocity control, negative for anti-clockwise movement
"velocity_max": max moving speed during velocity control, positive for clockwise movement

"num_motors": number of motors, currently 4 for 2 fingers gripper and 9 for 3 fingers gripper
"min_values": gripper minimum boundary position, an num_motor size array
"max_values": gripper maximum boundary position, an num_motor size array

"home_sequence": gripper home position, and a pre-home sequence when gripper can't go directly home. 2D array containing servo positions
```

