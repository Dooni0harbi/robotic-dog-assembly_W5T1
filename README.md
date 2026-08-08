# Robotic Dog Assembly using Onshape

This project demonstrates the complete mechanical assembly of a quadruped robotic dog using **Onshape**. The project includes importing CAD components, assembling all robot parts using Assembly Mates, and creating a complete Exploded View to clearly illustrate the robot's mechanical structure and assembly sequence.

---

# Software

- Onshape

---

# CAD Model Source

The robot CAD model was downloaded from **GrabCAD**.

https://grabcad.com/

---

# Onshape Assembly

**Onshape Project:**

[(Add your Onshape Assembly Link Here)
](https://cad.onshape.com/documents/3a48f3a815c11e9098848676/w/e8b28bb15a2a34b639556c3e/e/99295912e0dd47624cb0cb0b)
---

# Project Preview

## Final Robot Assembly
<img width="3296" height="2547" alt="Assembly 1 (6)" src="https://github.com/user-attachments/assets/e2ac494b-d0d1-49a8-b029-cfe9d5bde19d" />
<img width="3296" height="2547" alt="Assembly 1 (5)" src="https://github.com/user-attachments/assets/c8579f3b-561b-44c4-bbb9-2cc8a490300d" />
<img width="3296" height="2547" alt="Assembly 1 (7)" src="https://github.com/user-attachments/assets/f2379348-93a9-4423-adfd-3b7fece8c25c" />

---

## Exploded View


<img width="3296" height="2547" alt="Assembly 1 (3)" src="https://github.com/user-attachments/assets/1202af5c-7607-4531-856b-0aded5d2ac8d" />
<img width="3296" height="2547" alt="Assembly 1 (4)" src="https://github.com/user-attachments/assets/1ced7a6a-cddc-4615-bd9c-8f28b2b1053c" />


---
## Onshape Assembly

View the complete assembly model on Onshape:

🔗 **Onshape Project:**  
https://cad.onshape.com/documents/3a48f3a815c11e9098848676/w/e8b28bb15a2a34b639556c3e/e/99295912e0dd47624cb0cb0b

---
# Assembly Procedure

## Step 1
Download the complete robotic dog CAD model from **GrabCAD**, ensuring that all original part names remain unchanged.

## Step 2
Open your **Onshape** account.

## Step 3
Import every robot component individually into Onshape.

## Step 4
Create a new **Assembly** document.

## Step 5
Insert all imported parts into the assembly using **Insert**.

---

# Robot Base

## Step 6
Insert the robot base.

## Step 7
Fix the robot base by right-clicking the component and selecting **Fix** to prevent movement during assembly.

---

# Servo Installation

## Step 8
Insert the four servo motors.

## Step 9
Assemble each servo motor onto the robot base using three **Planar Mates**.

Apply the following mates:

- Match the side surface of the servo with the corresponding inner side surface of the robot base.
- Match the bottom surface of the servo with the upper mounting surface of the robot base.
- Match the lower front surface of the servo with its corresponding inner mounting surface.

Repeat the same procedure for all four servo motors.

---

# Body Cover Installation

## Step 10
Insert the robot body cover.

## Step 11
Position the cover above the robot base.

Apply three **Planar Mates**:

- Between the lower right edge of the body cover and the corresponding upper edge of the robot base.
- Between the lower rear edge of the body cover and the corresponding rear edge of the robot base.
- Between the opposing inner faces of the body cover and the robot base.

These mates fully constrain the body cover before installing the screws.

---

# Body Screw Installation

## Step 12
Insert the four body mounting screws.

Each screw passes through the body cover and is fastened directly to the corresponding servo.

Apply a **Fastened Mate** between:

- The underside of the screw head.
- The corresponding servo mounting hole.

Repeat this process for all four screws.

---

# micro servo arm Installation

## Step 13
Insert the four micro servo arms.

## Step 14
Attach every micro servo arm using a **Revolute Mate**.

Select:

- The inner cylindrical surface of the micro servo arm.
- The cylindrical opening of the servo output shaft.

Repeat for all four micro servo arms.

---

# Robot Leg Installation

## Step 15
Insert the robot legs.

> **Important:**  
> The right and left robot legs are different components. Always install each leg on its correct side.

## Step 16
Attach every robot leg to its corresponding micro servo arm.

Apply the following mates:

### Parallel Mate

Between:

- The outer side surface of the micro servo arm.
- The corresponding inner side surface of the robot leg.

### Cylindrical Mate

Between:

- The outer cylindrical surface of the micro servo arm.
- The corresponding inner cylindrical surface of the robot leg.

### Planar Mate

Between:

- The front outer surface of the micro servo arm.
- The matching inner surface of the robot leg.

Repeat the same procedure for the remaining three legs.

---

# Leg Screw Installation

## Step 17
Insert the four external leg screws.

Unlike the body screws, these screws remain visible after the final assembly.

## Step 18
Fasten each screw to its corresponding robot leg using a **Fastened Mate**.

Repeat for all four legs.

---

# Final Inspection

## Step 19

Verify that:

- Every component is fully constrained.
- All mates are correctly applied.
- The right and left legs are assembled correctly.
- Every component has the correct orientation.

Before selecting **Done**, always verify the component direction.

If necessary:

- Use **Flip Direction** to reverse the mate orientation.
- Use the **Rotation** option to correct the component angle.

---

# Exploded View

## Step 20

Create an **Exploded View**.

Separate all robot components while maintaining their assembly relationships.

Adjust the explode distances to clearly illustrate the complete assembly sequence.

---

# Learning Outcomes

- Importing CAD models into Onshape.
- Creating a complete robot assembly.
- Applying Planar, Fastened, Revolute, Parallel and Cylindrical Mates.
- Understanding mechanical assembly constraints.
- Creating a professional Exploded View.
- Organizing CAD assemblies using engineering best practices.

---

# Skills

- Onshape
- CAD
- Mechanical Design
- CAD Assembly
- Mechanical Assembly
- Robotics
- Engineering Drawing
- Exploded View

---

# Internship Task

This task was completed as part of the **Robotics Engineering Internship** at **Smart Methods** under the **Mechanical Track**. The project focused on engineering drawing, CAD modeling, mechanical assembly, and robot design using Onshape while developing practical skills in assembling robotic systems and creating professional engineering documentation.

