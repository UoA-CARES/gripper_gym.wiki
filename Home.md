Welcome to the Gripper-Code wiki!

To start running the grippers for training, run the command below with your congif file paths.
```
python3 training_loop.py 
--learning_config /home/anyone/gripper_local_storage/config/learning_config_ID1.json 
--env_config /home/anyone/gripper_local_storage/config/env_9DOF_velocity_config_ID1.json 
--gripper_config /home/anyone/gripper_local_storage/config/gripper_9DOF_config_ID1.json 
--object_config /home/anyone/gripper_local_storage/config/object_config1.json
```

For further instruction and explanation see:
- [Configurations](https://github.com/UoA-CARES/Gripper-Code/wiki/Configurations-File)
- [Environments](https://github.com/UoA-CARES/Gripper-Code/wiki/Environments)
- [Gripper functions](https://github.com/UoA-CARES/Gripper-Code/wiki/Gripper-Functions)