# Aidan Knipe

Final-year Mechatronic Engineering (Honours) and Computer Science student at UNSW Sydney, looking for graduate robotics roles from 2027. I build robots end to end: mechanisms, electronics, firmware and ROS 2 software.

## Projects

### Surgical robot teleoperation (honours thesis)

I moved a macro-micro surgical robot onto a UR16e and rebuilt its teleoperation stack on ROS 2 Jazzy and MoveIt Servo, then measured how well the arm follows the surgeon's hand against an independent NDI optical tracker.

- New position-streaming output cut lag 2.3 to 3.7 times, to 64 to 78 ms, with no joint faults
- Singularity guard returned the arm to within 0.5 mm of its start (default handling left it 172 mm away)
- 3D-printed and steel kinematic tool coupling re-seats to 17 to 27 µm rms in about 5.5 s

<p>
  <img src="https://raw.githubusercontent.com/aknipey/Honours-Thesis/main/media/photos/setup_lab_overview_ndi_touch_ur16e_phantom.jpg" alt="Touch stylus, UR16e arm, NDI tracker and phantom" width="38%">
  <img src="https://raw.githubusercontent.com/aknipey/Honours-Thesis/main/media/photos/micro_module_on_ur16e_tool_in_phantom_port.jpg" alt="Micro module on the UR16e with its tool in the phantom port" width="38%">
  <img src="media/tip.gif" alt="Continuum tip of the micro module bending" width="20%">
</p>

[Honours-Thesis](https://github.com/aknipey/Honours-Thesis) · [MacroMicroSurgicalRobot](https://github.com/aknipey/MacroMicroSurgicalRobot) · [ndi_tracking](https://github.com/aknipey/ndi_tracking)

### Recycling-sorting robot gripper (MTRN4231)

A team of four built a UR5e cell that picks rubbish off a moving conveyor and sorts it into bins using a wrist depth camera. I designed the gripper hardware and electronics: two Fin Ray fingers, each on its own servo so the grip matches the item's width, and a palm with a magnet and hall sensor to tell steel cans from aluminium. A Teensy runs the servos and sensor.

<p>
  <img src="media/gripper.gif" alt="Gripper picking a can and a bottle off the conveyor" width="45%">
  <img src="media/gripper_cad.png" alt="CAD of the Fin Ray gripper" width="30%">
</p>

### Climate data dashboard (COMP3900 capstone)

A team web app for a climate research client. Scientists load NetCDF, Zarr and CSV datasets, build analyses by snapping together Blockly blocks that generate Python, and lay the plots and notes out as a dashboard of panels. The Python runs on a FastAPI backend in Docker. React, TypeScript, Vite, Blockly, Dockview and Lexical on the front end. I made the most commits in a team of six.

<img src="media/dashboard.jpg" alt="Scientific Dashboard Builder with a Blockly workflow and animated ERA5 temperature maps of Australia" width="90%">

### Pacelab

A training dashboard for my Garmin data that estimates fitness, fatigue and race times. React and FastAPI, with the analytics in plain Python. [Garmin-API](https://github.com/aknipey/Garmin-API)

## Work

At WSP I lead a team of four building Revit automation tools for data centre design, including a cable tray router based on RRT*. The tools are used by 56 people and save about 90 engineering hours a month.

Before that I built [ENRS-App](https://github.com/aknipey/ENRS-App) as a contractor, which turns environmental lab results into report-ready exceedance tables.

<p>
  <img src="https://raw.githubusercontent.com/aknipey/ENRS-App/master/docs/screenshots/3-chemistry-file.jpg" alt="ENRS-App with guideline tables selected and lab files loaded" width="49%">
  <img src="https://raw.githubusercontent.com/aknipey/ENRS-App/master/docs/screenshots/4-result.jpg" alt="Exported exceedance table" width="49%">
</p>

## Skills

ROS 2, MoveIt, OpenCV, C++, Python, C#, TypeScript, React, Arduino and Teensy, UR arms, CAD, 3D printing, soldering

## Contact

[LinkedIn](https://www.linkedin.com/in/aidan-knipe-aa2588272)
