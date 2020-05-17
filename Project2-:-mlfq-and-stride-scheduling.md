# First step : MLFQ
## First Look  
![MLFQ_image](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/4f0ab83cd84b20fb618a9a576173d05a/MLFQ_image.PNG)
* **Basic Rules**
  - Less level number means higher priority. Higher priority queue will be processed Preferentially.
  - In same level, I use round robin scheduling. As you can see above, time quantum for round robin scheduling is vary from level to level.  
__Level 1 : t, Level 2 : 2t, Level 3 : 4t__
  - Priority assign : For new process, I assign to top priority(Level 1 Queue)
  - Priority change : Time slice is fundamental for managing priorities.
      * Priority boost : For preventing starvation, I'll reset priorities for certain time period.
      * Priority reduction : When process use its all time slice, its priority will be reduced.
      * Priority donation : For prohibiting adversarial case, I'll keep tracking each process's time slice.
  - Design issue
      * Time slice amount
      * Priority boost period

## Implementation(Abstraction Level)
* Fundamental : As you can see above, I'll implement MLFQ scheduler following basic rules faithfully.
* **Time slice amount** : First of all, time slice amount of each level will be different. That will be Level 1 < Level 2 < Level 3.  
I think this method is proper for MLFQ's purpose. Details of time slice will be written in report document after **CPU benchmark**.
* **Priority boost period** : I'll handle it for various way. Details of priority boost period will be written in report document after **CPU benchmark**.

# Second step : Combine the stride scheduling algorithm with MLFQ
## First Look
![Combination](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/b45846964ae45febf5a5eca340712eaa/Combination.PNG)
* **Basic Rules**
  - System call above picture requests the portion of CPU. Then CPU respond to System call. This progress will be used to calculate **stride**.
  - Including system call, all process are able to get at most 80% of CPU time.
  - The rest of 20% of CPU time is for the MLFQ scheduler.
  - Design issue
      * Stride Scheduling
         - When it comes to equal pass value(Such as initial state)
      * Combination

## Implementation(Abstraction Level)
* Fundamental : I'll keep in mind Basic Rules.
* Stride Scheduling : When it comes to equal pass value(Such as initial state), to determine which process will be first started is tricky question. Considering fairness, choosing process that has largest stride is good choice. On the other hand, considering starvation problem choosing process that has least stride is also good choice. I'll experiment both ways, then report in my document later.
* Combination : There are two ways of inputs.

  **1. MLFQ Scheduling(Default)** : MLFQ Scheduling is default way. Inputs which have no special arguments(CPU proportion) will be scheduled in MLFQ way.
 
  **2. Stride Scheduling** : If there are special arguments(CPU proportion), I'll switch MLFQ Scheduling to Stride Scheduling. As I mentioned above, special arguments will be treated in System call. These special processes(Since MLFQ is Default way, I'll call Stride special case) will be scheduled in Stride Scheduling.  
I'll keep in mind that CPU time of total Stride Scheduling process is at most 80%. 
#### As I'm in just design level, this document can be changed later in real implementation level.  
#### I'll report all change in my document.