# GAME_PROGRAM-EX--4
EXP 4 - Attach Rifle with character mesh and implementation bullet spawn from Rifle
```
NAME: THAMARAISELVI V
REG NO: 212225040467
Date: 04-11-2026
```
## AIM:
To create an aiming system (attach and aim a rifle with a character) in Unreal Engine,you’re using a third-person character and a rifle skeletal mesh.

## PROCEDURE: 
1.Attach the Rifle to the Character
Import the Rifle Skeletal Mesh into Unreal Engine. Open your Character Blueprint (e.g., BP_ThirdPersonCharacter). In the Components tab: Add a Skeletal Mesh or Static Mesh component (name it Rifle). Set its Skeletal Mesh to your rifle asset.

2.Attach the Rifle to a socket on the character’s skeleton:
In the Rifle component, set the Parent Socket to something like hand_r (right hand socket).
Manually attach in Event Graph:
Rifle->AttachToComponent(
    Mesh,
    FAttachmentTransformRules::SnapToTargetNotIncludingScale,
    "hand_rSocket"
);

3. Add Aiming Mechanism
Create a Boolean variable called IsAiming. Set up Input in Project Settings: Go to Edit > Project Settings > Input. Add an Action Mapping named Aim (e.g., Right Mouse Button).

4. Adjust Camera When Aiming
Add a Camera Boom and Follow Camera.

In Event Graph:
When IsAiming = true, the camera zooms in by reducing the Field of View (FOV) and slightly shifts towards the character's shoulder to provide a better aiming view.

## OUTPUT:

<img width="1135" height="917" alt="image" src="https://github.com/user-attachments/assets/80217146-9e53-405e-a2c6-2ff8a7a92487" />


<img width="1280" height="963" alt="image" src="https://github.com/user-attachments/assets/3dc09e9c-6dcd-4360-a2c4-aa73965cedda" />

## RESULT:

Attach Rifle with character mesh and implementation bullet spawn from Rifle is successfully done.




