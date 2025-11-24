FED4 burns ~6-7mA of power during LightSleep (this is the default sleep state we use, as DeepSleep is too laggy to reboot the device every time in real world use).  Default behavior wakes the device every 7s to check the motion sensor, this can be modified. 

With a 4400mAh battery FED4 should last **~30 days in standby**, with actual runtime dependent on the behavioral task, how often the pellet dispenser motor is actuated, etc.
<img width="600" alt="image" src="https://github.com/user-attachments/assets/a36ebaf9-b526-48e0-8832-8767b45699a3" />


<br>
<br>
Note: If you set  fed4.sleepyLEDs = false (to keep LEDs on during lightSleep) it will burn an extra ~2-3mA. See power consumption during lightSleep with left poke LEDs on at level 10: <br>
<img width="600" alt="image" src="https://github.com/user-attachments/assets/e6d2a32e-b1ee-4794-a5bb-c3c7194dfbe0" /><br>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/bb9e0a21-bda7-4878-a598-5aab99da18e1" />
<p>
<p>

If you leave LDO2 on (this contains many sensors and the pellet well IR beams) it will burn ~10mA during lightSleep:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/0e26d4ea-3737-4558-afe9-a02b3ad6b944" />

