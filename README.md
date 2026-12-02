# Mohamed-Essadak Rakah

Mechanical Engineering @ UMass Amherst · UMass Aeronautics (AIAA Design/Build/Fly)

*I build things that fly, think, and move.*

🌐 **[morakah-hub.github.io](https://morakah-hub.github.io)** · <mrakah@umass.edu> · [LinkedIn](https://www.linkedin.com/in/mohamed-essadak-rakah)

**Open to internships and research positions in robotics, AI, and mechanical engineering.**

---

I'm a second-year mechanical engineering student and an airframe structures engineer on the UMass Aeronautics Design/Build/Fly team. I design, build, and repair robots, drones, and aircraft, from CAD in Onshape to the wiring and flight-controller setup that makes them run, using whatever manufacturing process gets the job done. I learn how a system works, then build my own version.

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/awras-catapult.jpg" alt="AWRAS 1.2 sitting on its launch catapult" width="220"><br><sub>AWRAS 1.2 on the launch catapult I built</sub></td>
    <td align="center" width="33%"><img src="assets/awras-preflight.jpg" alt="Preflight check on AWRAS 1.2 at the field" width="220"><br><sub>Preflight check before the catapult flight</sub></td>
    <td align="center" width="33%"><img src="assets/line-tracker.jpg" alt="Line-tracking robot" width="220"><br><sub>Line-tracking robot, 1st place twice</sub></td>
  </tr>
</table>

---

## Projects

### Aerospace & UAVs

| Project | Description |
| --- | --- |
| ✈️ [**AWRAS**](https://github.com/morakah-hub/AWRAS-1.0)<br>3D-printed flying-wing UAV program | 📐 [**1.0 — Where it started**](https://github.com/morakah-hub/AWRAS-1.0) · fuselage came out too small to build, so it became 1.1. All the design work and analysis lives here. **Start here.**<br>🛠️ [**1.1 — Built in Qatar**](https://github.com/morakah-hub/AWRAS-1.1) · printed, wired, ready, never got to fly because of logistics.<br>🚀 [**1.2 — Flew, then crashed**](https://github.com/morakah-hub/AWRAS-1.2) · the catapult got it flying for about 10–15 m, then the control surfaces brought it down.<br>🤖 [**1.3 — Autonomous**](https://github.com/morakah-hub/AWRAS-1.3) · the current aircraft: one-piece wing halves, printed hinges, and a Raspberry Pi 5 that sees and steers. Became an autonomous balloon popper at HackUMass XIV. First flight next.|
| [RC Aircraft Development](https://github.com/morakah-hub/RC-Aircraft-Development) | Iterative fixed-wing development documenting the design, construction, testing, failures, and lessons learned across multiple RC aircraft. |
| [Drone Projects](https://github.com/morakah-hub/Drone-Projects) | Multirotor builds focused on FPV systems, electronics integration, and experimental aerial platforms. |

### Robotics & Manufacturing

| Project | Description |
| --- | --- |
| 🦾 [**TIWIZI Robotics**](https://github.com/morakah-hub/TIWIZI-Robotics) | My robot-arm simulation lab: a 7-joint Franka Panda in MuJoCo with PID, MPC and computed-torque control, collision-aware motion planning, contact-only pick-and-place (120/120 placements within 10 mm, up to 1.15 kg), recovery when a coworker moves the part, and a learned dynamics model (world model) trained on a desktop GPU. Found a MuJoCo collision bug along the way, now reported upstream. Coded with AI agents I direct. |
| [CNC Router](https://github.com/morakah-hub/cnc-router-umass-aero) | Getting the UMass Aeronautics airframe team off manual carbon fiber cutting. Designed a router from scratch, then sourced a used machine instead and documented why. Now cutting foam for our CF molds, with a spindle and dust-vacuum upgrade next so it can cut CF sheets. |
| [PromptoPal](https://github.com/morakah-hub/Helper-Robot) | Assistive robot that finds a person at scheduled times and prompts them to start daily tasks, built to help people with disabilities get started on their routines. Two-person project; I designed the chassis in Onshape and the power and motor-drive circuitry, and did the wiring and fabrication. Now fully assembled. |
| [Line Tracking Robot](https://github.com/morakah-hub/line-tracking-robot) | Line-following robot I competed with for OBK Robotics, the club I founded in high school. 1st place at the 15th Arab Robotics Competition (50 teams) and the 16th Qatar Schools Robotics Competition. **My role:** edited and tuned its code, upgraded its motors, kept it running with repairs (motor soldering, tires), and handled the team logistics. The robot itself was inherited, not designed by me. |

### Fun projects with AI agents

Side projects where I pick the question and run the experiments, and AI agents write most of the code.

| Project | Description |
| --- | --- |
| [Vikings in Debt](https://morakah-hub.github.io/fun/vikings-in-debt.html) | A funny low-poly 3D Viking raiding game that runs in the browser (three.js). Playable beta. |
| bai lab | Brain-inspired AI that learns only from "right" or "wrong". Took my first spiking brain from 30% to 98% on 8×8 handwritten digits, and 95% on MNIST. |

---

## Skills

**Design & Manufacturing** `Onshape CAD` `FDM 3D Printing` `Carbon Fiber Layup` `Rapid Prototyping`

**Shop Tools** `3-Axis CNC Router` `Manual Mill` `Drill Press` `Plasma Cutter` `Bandsaw` `Laser Cutter`

**Electronics** `Arduino` `Power Distribution` `Soldering & Wiring` `Sensor Integration`

**Aerospace** `Aircraft Design` `Aerodynamic Analysis (XFOIL)` `Flight Testing` `INAV Flight Controllers` `RC Electronics`

**Software** `Git / GitHub` `MATLAB (coursework)`

---

## Currently working on

- Building **TIWIZI Robotics**: the arm now has a learned model of its own dynamics; next is keeping it accurate beyond half a second
- Getting **AWRAS 1.3** ready for its first flight, with the autonomous guidance from HackUMass on board
- Upgrading the team's CNC router with a new spindle and a carbon fiber dust vacuum, so it can cut CF sheets
- Testing **PromptoPal**, now that it's fully assembled
