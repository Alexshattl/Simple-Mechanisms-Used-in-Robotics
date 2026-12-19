# **SIMPLE MECHANISMS USED IN ROBOTICS** 

_Functionality • Forces • Torques • Applications_ 

A concise engineering guide to the mechanical elements that transmit, transform and control motion in robotic systems. 

## Gear pair: speed-torque conversion 



<!-- Start of picture text -->
Input torque τ1<br>Meshing teeth<br>Driver Driven<br>N₁ teeth Nutphtorque T2<br><!-- End of picture text -->

#### **1. Mechanical principles used throughout robotics** 

A robot uses mechanisms to transmit power from actuators (electric motors, hydraulic cylinders or pneumatic actuators) to links, wheels, grippers and tools. A mechanism can change the magnitude or direction of a force, convert rotation into translation, or constrain the path of a moving part. 

##### **Force, torque and mechanical advantage** 

- Force (F), measured in newtons (N), produces linear acceleration or balances an external load. In a simple static case, the net force is zero. 

- Torque (τ), measured in newton-metres (N·m), is the turning effect of a force about an axis: τ = r F sin(θ). Here r is the distance from the axis to the point of application and θ is the angle between r and F. 

- Mechanical power is the rate of doing work. For rotation, P = τω; for translation, P = Fv. An ideal mechanism trades force for speed or torque for angular speed; it does not create power. 

- Efficiency η accounts for friction, deformation and other losses: η = P_out / P_in. Real mechanisms always have η < 1. 

Important distinction: force is associated with linear motion; torque is associated with rotation. A motor's rated torque is not the same as the force available at the robot's end-effector. 

Simple Mechanisms Used in Robotics  |  Engineering study guide 

#### **2. Levers and pivoted links** 

### Lever: force multiplication through a pivot 



<!-- Start of picture text -->
Input fprce F1 Outputforce F₂<br>Effort arm r1 Load arm r₂<br>Fulcrum<br><!-- End of picture text -->

##### **Function and operation** 

A lever is a rigid member that rotates about a fixed pivot (fulcrum). The actuator applies an input force at one point; the load or end-effector experiences an output force at another. Changing the distances to the pivot changes the force ratio and movement range. 

##### **Forces and torques** 

Both input and output forces create moments about the pivot. In static equilibrium, the clockwise and counterclockwise moments balance. The pivot also carries a reaction force. 

##### **Useful relationships** 

- Ideal moment balance: F₁r₁ = F₂r₂ (forces perpendicular to the lever). 

- Mechanical advantage: MA = F₂/F₁ = r₁/r₂. 

- General torque: τ = rF sin(θ). 

##### **Advantages, limitations and robotic uses** 

Advantages: Simple, inexpensive, and capable of force amplification when the effort arm is longer than the load arm. 

Limitations: Force amplification reduces output displacement and speed for a given input rotation; joints and pivots experience bearing loads and friction. 

Typical applications: Gripper fingers, parallel-jaw linkages, foot mechanisms, compliant fingers and actuator linkages. 

Simple Mechanisms Used in Robotics  |  Engineering study guide 

#### **3. Gear trains** 

## Gear pair: speed-torque conversion 



<!-- Start of picture text -->
Input torque τ1Meshing teeth<br>Driver Driven<br>N₁ teeth Nzuteethtorque T2<br><!-- End of picture text -->

##### **Function and operation** 

Gears are toothed wheels that mesh to transmit rotation between shafts. A driver gear turns a driven gear. The tooth contact prevents slip (ideally), giving a predictable speed ratio. Multiple gears can form a compact gearbox. 

##### **Forces and torques** 

Tooth contact produces tangential force at the pitch circle. This force creates torque on each gear. Shaft bearings carry radial and sometimes axial loads; gear teeth experience bending and contact stress. 

##### **Useful relationships** 

- For a simple external pair: ω₂/ω₁ = −N₁/N₂. 

- Ideal torque ratio: τ₂/τ₁ = −N₂/N₁. 

- With efficiency η: |τ₂| ≈ η |τ₁| (N₂/N₁). 

##### **Advantages, limitations and robotic uses** 

Advantages: Compact, accurate speed reduction; can increase output torque and provide repeatable positioning. 

Limitations: Backlash, noise, lubrication needs, wear and alignment sensitivity. High reduction ratios can increase reflected inertia. 

Typical applications: Robot joint reducers, servo gearboxes, differential drives, grippers, pan-tilt units and mobile robot transmissions. 

Simple Mechanisms Used in Robotics  |  Engineering study guide 

#### **4. Belt and pulley drives** 

## Belt and pulley transmission 

#### Belt tension transmits force 



<!-- Start of picture text -->
Drine<br>Small pulley<br>Large pulley<br><!-- End of picture text -->

##### **Function and operation** 

A belt connects pulleys on separate shafts and transmits motion through friction or teeth (in a synchronous belt). Rotation of the driving pulley pulls the belt, which turns the driven pulley. The shafts can be spaced farther apart than with gears. 

##### **Forces and torques** 

The tight-side and slack-side belt tensions differ. Their difference creates the transmitted torque. Belt pretension also loads the pulley shafts and bearings. 

##### **Useful relationships** 

- For a no-slip belt: ω₁D₁ ≈ ω₂D₂. 

- Pulley torque: τ = (T_tight − T_slack)r. 

- Power transmitted: P = (T_tight − T_slack)v_belt. 

##### **Advantages, limitations and robotic uses** 

Advantages: Quiet, lightweight, economical and useful for remote transmission; belts can absorb shock and vibration. 

Limitations: Elastic stretch can reduce positioning stiffness; friction belts may slip. Tension must be adjusted and belts can wear. 

Typical applications: Cartesian robot axes, 3D-printer and CNC gantries, conveyor systems, mobile robot drives and remote motor placement. 

Simple Mechanisms Used in Robotics  |  Engineering study guide 

#### **5. Slider-crank mechanism** 

### Slider-crank: rotary-to-linear motion 



<!-- Start of picture text -->
Rotaryhput<br>Connecting rod<br>Linear output<br>Crank<br>Slider<br><!-- End of picture text -->

##### **Function and operation** 

A crank rotating around a fixed shaft is connected by a rod to a slider constrained to move along a straight guide. The crank converts continuous rotation into reciprocating linear motion. Reversing the arrangement can also convert linear actuator motion into rotation over a limited range. 

##### **Forces and torques** 

The connecting rod carries axial force and may experience compression or tension. The slider guide reacts transverse forces. The crankshaft experiences torque that varies with crank angle and load. 

##### **Useful relationships** 

- Crank-tip speed: v = rω (for the crank pin). 

- Approximate slider stroke: S = 2r. 

- Virtual-work relation: τω = Fv (ideal, instantaneously). 

##### **Advantages, limitations and robotic uses** 

Advantages: Simple, robust and capable of producing repeated linear strokes. 

Limitations: Slider speed and mechanical advantage vary through the cycle; side loads cause guide friction. Deadcentre positions can reduce useful output motion. 

Typical applications: Reciprocating grippers, pumping mechanisms, walking robots, compact actuators and mechanisms that need cyclic linear motion. 

Simple Mechanisms Used in Robotics  |  Engineering study guide 

#### **6. Four-bar linkage** 

### Four-bar linkage: controlled path and orientation 



<!-- Start of picture text -->
Coupler link<br>Input<br>Fixed frame<br><!-- End of picture text -->

##### **Function and operation** 

A four-bar linkage consists of four rigid links connected by four revolute joints; one link is usually fixed as the frame. Rotation of an input crank drives a coupler and an output rocker or crank. Link lengths determine the output motion, path and transmission angle. 

##### **Forces and torques** 

Each pin joint transfers reaction forces. Links carry axial loads and bending depending on geometry. The input torque must overcome the external load and friction; near toggle positions, internal forces can become large. 

##### **Useful relationships** 

- Planar mobility (generic): M = 3(n−1) − 2j₁ − j₂; for a four-bar with n=4 and four revolute joints, M=1. 

- Instantaneous power: τ_inω_in ≈ τ_outω_out (ideal). 

- Force and torque ratios vary with configuration; use virtual work or static equilibrium for a specific geometry. 

##### **Advantages, limitations and robotic uses** 

Advantages: Can generate a useful end-effector path with only one actuator; robust and mechanically synchronized. 

Limitations: Motion is geometry-dependent; singular/toggle configurations can cause poor controllability and high joint loads. 

Typical applications: Robot leg linkages, gripper couplers, parallel mechanisms, deployable structures and compact motion-guiding systems. 

Simple Mechanisms Used in Robotics  |  Engineering study guide 

#### **7. Lead screws and ball screws** 

### Lead screw: rotary-to-linear motion with high force 



<!-- Start of picture text -->
Torquet<br>Nut / carriage<br>Linear force 5<br>Lead screw<br><!-- End of picture text -->

##### **Function and operation** 

A screw converts shaft rotation into linear travel of a nut or carriage. When the screw rotates, the helical thread advances the nut. A lead screw typically uses sliding contact; a ball screw uses recirculating balls to reduce friction. 

##### **Forces and torques** 

The motor supplies torque to overcome the axial load and friction. The screw is loaded axially, while its supports carry thrust and radial reactions. Long screws must be checked for buckling and critical speed. 

##### **Useful relationships** 

- Ideal axial force: F = 2πτ / L, where L is screw lead (distance advanced per revolution). 

- With efficiency η: F ≈ 2πητ / L. 

- Linear speed: v = nL, where n is revolutions per second. 

##### **Advantages, limitations and robotic uses** 

Advantages: High force, precise linear positioning and compact packaging. Ball screws can provide high efficiency and low backlash. 

Limitations: Sliding lead screws can be inefficient and wear; ball screws may back-drive and require careful support, alignment and protection from contamination. 

Typical applications: Linear robot axes, lifting columns, precision stages, electric grippers, Z-axes and actuator modules. 

#### **8. How to select a mechanism for a robot** 

1. Define the required output: rotation, linear travel, a constrained path, gripping force or speed reduction. 

Simple Mechanisms Used in Robotics  |  Engineering study guide 

2. Calculate the load at the output, including payload weight, acceleration, friction and external contact forces. 

3. Determine required output torque or force and speed. For a rotating joint, estimate τ_load = F_load × perpendicular moment arm. 

4. Choose a transmission ratio or geometry that meets the load and speed requirements while leaving a safety margin. 

5. Check efficiency, backlash, stiffness, wear, lubrication, noise, size, mass and maintenance. 

6. Check structural strength: shafts in torsion, links in tension/compression and bending, gear teeth in contact/bending, and screws for buckling. 

7. Validate the design using free-body diagrams, static calculations, dynamic simulation and physical testing. 

#### **9. Worked example: sizing a simple geared robot joint** 

Suppose a robot arm must support a 2 kg payload whose centre of mass is 0.25 m from the joint axis. Ignore link weight and acceleration for this first estimate. 

Payload force: F = mg = 2 × 9.81 = 19.62 N. 

Static joint torque: τ = Fr = 19.62 × 0.25 = 4.91 N·m. 

If a gearbox has a 5:1 reduction and 90% efficiency, the approximate motor torque required is τ_motor = τ_output/(5 × 0.90) = 1.09 N·m. 

This is only a static estimate. A real design must add link mass, acceleration, friction, cable forces and an appropriate safety factor. The motor must also satisfy the required speed and thermal limits. 

#### **10. Key takeaways** 

- Mechanisms transform and transmit motion; they do not create energy. 

- Levers and linkages shape force and motion through geometry. 

- Gears and belts transmit rotation and trade speed for torque. 

- Slider-cranks and screws convert rotary motion into linear motion, but their force–speed behaviour is different. 

- Correct sizing requires both force/torque calculations and checks on stiffness, strength, efficiency and dynamic behaviour. 

_Educational note: equations are idealised starting points. For final engineering design, include real geometry, friction, dynamic loads, material properties, fatigue and applicable safety standards._ 

Simple Mechanisms Used in Robotics  |  Engineering study guide 

