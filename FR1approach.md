# FED4 Approach Task

### Overview
The FED4 Approach task is a behavioral paradigm designed to assess approach behavior in mice using the FED4 operant feeder system. This task requires the mouse to perform a specific sequence of actions in order to earn food pellets, thereby coupling operant responding with spatial approach.

### Task Structure

Trial initiation:
The trial begins when the mouse performs a nose poke in the left port.  
Approach requirement: After the left poke, the mouse has a 2-second window to approach the center port, which is monitored with a VL53L4CD ToF sensor.  

Outcome contingencies:  
1. Approach within 2 seconds → a pellet is dispensed into the food well.
2. No approach within 2 seconds → no pellet is delivered, and the trial ends.

### Event Logging

Each event is logged in the FED4 system under the Event column.
Relevant event codes:
Left → initiation poke.
Approach → center port entry within 2s.
No_approach → failure to enter center within 2s.
PelletDrop → pellet dispensed (only occurs after a valid Approach).
PelletTaken → pellet retrieved by the mouse.

### Data Analysis

Cumulative counts of Approach and No_approach events can be plotted over time to quantify success rates and engagement.  
<img width="600" alt="{64160C6C-9F96-43C4-BD86-1138EE6B7E05}" src="https://github.com/user-attachments/assets/2c12d765-551f-4c05-ac11-32c1155d4d3b" />


Retrieval Time distributions provide additional measures of latency and motivation.  
<img width="600" alt="{1596B0AA-003E-49CC-A15E-7406354D6B1E}" src="https://github.com/user-attachments/assets/a3ac7c47-5ffe-492d-9f20-048bb5fffc7b" />

