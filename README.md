# Chayanin Chamachot · Robotics and vision

[Open the five projects](https://fjkrch.github.io/robotics-research-videos/)

## Robotics AI Coding Challenge · Thai dance on a Unitree G1

As technical lead, I designed and built the entire evaluation system for this Thai dance challenge, organized by MIT Media Lab and Bangkok Bank. Ten teams submitted controllers for a Unitree G1 humanoid.

I converted dance videos into reference movements for the G1, built the AWS submission portal and wrote the MuJoCo scoring software. I designed 24 trials per controller across six environments and four starting poses. Controllers needed at least 18 completed trials and organizer approval to be eligible for the live final.

### [Physical Unitree G1](https://fjkrch.github.io/robotics-research-videos/g1.html) · 00:14

Watch the right panel as the G1 shifts its weight to step sideways. The overhead tether supports the robot during this physical test. The other panels show the dancer and the reference motion.

### [G1 in MuJoCo](https://fjkrch.github.io/robotics-research-videos/g1.html#simulation) · 00:22

The simulated controller holds its starting pose for four seconds. Compare the timing of the first step with the reference and watch whether the supporting foot slides.

### [Six environments](https://fjkrch.github.io/robotics-research-videos/g1.html#evaluation) · 00:26

One controller follows the same Street routine in six MuJoCo environments. Compare flat ground with rough terrain, pushes, sensor bias and delay. The yellow arrows show push direction. A fall freezes the score for that run.

## Teleoperation and computer vision

### [Parallel mechanism control](https://fjkrch.github.io/robotics-research-videos/twin.html) · 00:04

I built a MuJoCo model of two robot arms with parallel shoulder and wrist mechanisms. In this simulation, scripted Quest inputs move one arm and close its gripper, then repeat the action on the other side.

### [OpenArm teleoperation](https://fjkrch.github.io/robotics-research-videos/openarm.html) · 00:27

The operator uses Meta Quest controllers to guide the arm toward the colored blocks. Watch the gripper follow the operator’s hand as it moves from the tray to the table. This demonstration uses manual control.

### [Before the Gripper Closes](https://fjkrch.github.io/robotics-research-videos/gripper.html) · 00:15

What if a robot could flag a likely failure before its fingers close? In this simulation, the left gripper continues its routine. On the right, the classifier intervenes. The two clips illustrate the decision.

### [Handshape recognition](https://fjkrch.github.io/robotics-research-videos/handshape.html) · 02:33

In this workshop talk, I explain how angles between finger joints help a model recognize signs across different camera views. The experiments cover four manual alphabets and use static hand poses.

The first two G1 films stream from the [original project](https://github.com/fjkrch/robotics-ai-coding-challenge-demo). The six-environment replay shows one of the four starting poses in the full evaluation.
