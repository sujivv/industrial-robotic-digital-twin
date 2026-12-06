# Extracted ROS 2 robotic arm workspace source

This archive contains the source files found in the uploaded workspace, with build/, install/, and log/ artifacts excluded.

Packages found:
- robotic_arm_description
- robotic_arm_moveit_config

Important inspection notes:
- The URDF/Xacro file contains link geometry only; it does not define the six joints referenced by the SRDF and controller configuration.
- The SRDF references joint_1 through joint_6 and defines an end-effector group named `lala` with `base_link` as parent_link.
- The included source does not contain an automatic pick-and-place/manipulation node, grasp logic, object spawning logic, or application-level MoveIt motion-planning script.
- The description package's display.launch.py contains a machine-specific absolute path (`/home/sujiv/robotic_arm_ws/...`).
- The files identify a generic `robotic_arm` model; they do not establish that this is the Addverb Syncro-5 model.

This is an extraction of the uploaded source, not a verified, runnable reconstruction. Do not claim missing functionality or robot-specific details until the original files are recovered and tested.
