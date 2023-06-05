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