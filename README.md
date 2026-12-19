# Chayanin Chamachot · Robotics and vision

[Watch the video portfolio](https://fjkrch.github.io/robotics-research-videos/)

The player opens on a tethered Unitree G1 test. Select a film to compare hardware, simulation and research. Turn on sound for the narrated demonstrations.

### [Physical Unitree G1](https://fjkrch.github.io/robotics-research-videos/index.html) · 00:14

Watch the right panel as the G1 shifts its weight to step sideways. The overhead tether supports the robot during this physical test. The other panels show the dancer and the reference motion.

### [G1 in MuJoCo](https://fjkrch.github.io/robotics-research-videos/simulation.html) · 00:22

The simulated controller holds its starting pose for four seconds. Compare the timing of the first step with the reference and watch whether the supporting foot slides.

### [Six environments](https://fjkrch.github.io/robotics-research-videos/evaluation.html) · 00:26

One controller follows the same Street routine in six MuJoCo environments. Compare flat ground with rough terrain, pushes, sensor bias and delay. The yellow arrows show push direction. A fall freezes the score for that run.

### [Dual-arm digital twin](https://fjkrch.github.io/robotics-research-videos/twin.html) · 00:08

Scripted Quest test inputs move each simulated arm and close each gripper in turn. The camera then switches to the workbench as both arms move together. This is a simulation replay with no live operator or motors connected.

### [OpenArm teleoperation](https://fjkrch.github.io/robotics-research-videos/openarm.html) · 00:27

The operator uses Meta Quest controllers to guide the arm toward the colored blocks. Watch the gripper follow the operator’s hand as it moves from the tray to the table. This demonstration uses manual control.

### [Before the Gripper Closes](https://fjkrch.github.io/robotics-research-videos/gripper.html) · 00:15

What if a robot could flag a likely failure before its fingers close? In this simulation, the left gripper continues its routine. On the right, the classifier intervenes. The two clips illustrate the decision.

### [Handshape recognition](https://fjkrch.github.io/robotics-research-videos/handshape.html) · 02:33

In this workshop talk, I explain how angles between finger joints help a model recognize signs across different camera views. The experiments cover four manual alphabets and use static hand poses.

The first two Unitree G1 films stream from the [original project](https://github.com/fjkrch/robotics-ai-coding-challenge-demo). The anonymized six-environment replay shows one standing start. The full evaluator used four starts. The dual-arm replay uses scripted test inputs. The OpenArm video shows manual teleoperation. The grasp video illustrates the screening rule. It does not measure autonomous success on hardware.
