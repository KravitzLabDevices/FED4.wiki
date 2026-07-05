# Free Feeding
The Free Feeding program configures FED4 to automatically dispense pellets on a timed interval without requiring any nose pokes. This allows animals to consume food freely, while FED4 logs pellet removal timestamps. Fun fact: This was the ONLY task [the original FED](https://pmc.ncbi.nlm.nih.gov/articles/PMC4884551/) ran!

## What can this task measure?
The total number of pellets taken can be converted to calories to estimate the total amount eaten each day. Keep in mind that animals don't necessarily eat every pellet they take. They can drop the pellets on the floor, resulting in left over pellets at the end of the session.  This should be taken into account when estimating total food consumption. See [Barrett et al](https://pubmed.ncbi.nlm.nih.gov/40541188/) to learn more about this behavior.

In addition to the total intake, the pattern of pellets removed can be used to determine day/night feeding, circadian feeding, and meal size, meal duration, and rate of eating within meals.

<br>

## Task Code
```
#include <FED4.h>               // include the FED4 library

FED4 fed4;                      // start FED4 object

void setup() {
  fed4.begin();                 // initialize FED4 hardware
  fed4.useMotionSensor = false;
}

void loop() {
  fed4.run();                   // run this once per loop
  fed4.feed();                  // feed one pellet
}

```

<br>

## Example Data
[Example data from the Free feeding task on FED4 is here](https://github.com/KravitzLabDevices/FED4/tree/main/extras/example_data/Free_feeding)

<br>

## Analysis notebook
[This notebook](https://colab.research.google.com/drive/1EtOZjx5GHJh3z3Qpf9MkGAATXEjThKoW?usp=sharing) provides an analysis workflow for this task.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/52d8d9e2-122f-4f02-8b31-d98c0ac0e842" />

<br>
<br>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/505423a3-d607-4269-b5e0-5f1655ec5ece" />

<br>
<br>
<br>

<img width="475" alt="image" src="https://github.com/user-attachments/assets/2aada52a-e85d-4cce-a407-76ed28f8e1ee" />

<br>
<br>
<br>

<img width="475" alt="image" src="https://github.com/user-attachments/assets/596ce90a-e8f4-45e7-8980-70179b97fe81" />


<br>
<br>
<br>
<br>

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fed5700b-9494-4b9c-a126-11f48d72fb10" />
