# Class D Audio Amplifier for Low-Level Signals


## Overview
This project implements a Class D audio amplifier for amplifying low-level audio signals such as stethoscope output or general audio sources. The design follows a three-stage architecture using PWM switching and an H-bridge power stage for efficient push-pull driving.

<img width="973" height="440" alt="image" src="https://github.com/user-attachments/assets/91c2cfab-11fc-4652-aab9-4701193682f1" />
<img width="1116" height="472" alt="image" src="https://github.com/user-attachments/assets/e3b9a267-4628-4770-88f4-e45faa6ac330" />
<img width="1301" height="353" alt="image" src="https://github.com/user-attachments/assets/01ae8e36-1b8c-4a31-a4ad-cfc7b6ecee86" />

## Architecture


### 1. PWM & Square Wave Generation  

-
 Converts input audio into PWM representation  
-
 Defines switching frequency for Class D operation  
-
 Forms the control signal for the power stage  

### 2. Comparator Stage  

-
 Generates inverted PWM signal  
-
 Ensures proper complementary drive  
-
 Prepares signals for H-bridge switching  

### 3. H-Bridge Power Stage  

-
 Provides push-pull current through the load  
-
 Enables high efficiency compared to linear amplifiers  
-
 Drives the speaker with bidirectional current flow  

### 4. Output Filter & Summing  

-
 Band-limited reconstruction (156–625 Hz)  
-
 Removes high-frequency switching components  
-
 Final audio signal obtained at adder stage  
 

 ## Observations

-
 Switching noise appears before filtering  
-
 Filter bandwidth directly affects audio clarity  
-
 Comparator propagation delay influences distortion  
-
 H-bridge reduces power dissipation significantly  

 ## Tools Used
-
 Function Generator  
-
 Oscilloscope  
-
 Breadboard implementation  
-
 Basic analog components [MCP6004(opamp ic), LM339 comparator, CD6004 inverter etc)



