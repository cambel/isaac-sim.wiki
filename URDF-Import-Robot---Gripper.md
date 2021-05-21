# Importing UR robots to Isaac sim
Documentation: [original](https://docs.omniverse.nvidia.com/app_isaacsim/app_isaacsim/urdf.html#import-custom-urdf)

1. Convert the official urdf.xacro to urdf
`xacro --inorder ur5e_joint_limited_robot.urdf.xacro -o ~/o2ac-ur/ur5e.urdf`

2. Copy the meshes and the newly created urdf to a folder in nucleus or within the isaac-docker
e.g. `/isaac-sim/_build/linux-x86_64/release/data/urdf/universal_robots/`

3. Do the same for the gripper (step 1 and 2)
4. Add the gripper to the robot by following [this](https://docs.omniverse.nvidia.com/app_isaacsim/app_isaacsim/urdf.html#extending-with-an-articulated-gripper)
    1. Add the gripper.usd to the ee_link if exists, or created as suggested in the documentation
    2. Move the gripper out of the ee_link and into the robot
    3. Add a fixed joint between the wrist_3_link (or last link of your robot) and the base_link of the gripper (INSIDE THE gripper.usd!)

        e.g. `wrist_3_link` -> `robotiq_85_gripper/robotiq_85_gripper_base_link`

