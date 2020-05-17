# **First step : MLFQ(3 LEVEL)**
## **Overview**
**trap.c**
![trap.c_img](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/cee0a4290fe773a43d6756eae1af562b/proc.h_img.png)

**proc.c**
![proc.c_img](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/cf667a5e56fd001ffc0339f5e19526e9/proc.c_img.png)

## **Flow**
### 1. Initialize
- In allocproc function, process will be in the highest level queue.

### 2. Scheduling
- When yield function is called, manage process' priority if yield is called from timer interrupt.
- Then yield function calls sched function, and sched function calls scheduler function.
- In scheduler function, first select process' priority to execute.(It must be the highest priority of all processes whose state is RUNNABLE.)
- Once priority is selected, search the process will be executed in ptable.
- Then switch to selected process.

### 3. Terminate
- When process is finished, it reaches exit function.

### + Clock manage
- Total clock is managed when timer interrupt situation occurs.
- Only timer interrupt situation adds current process' time slice then manage priority.(Not user yield situation)
- Time clock standard is 1 tick(10ms).
- Priority boost occurs when total clock reaches 100 ticks.
- Each priority is manged when process' time slice reaches 5 ticks, 10 ticks, 20 ticks.(There are 3 level queues.)

## **Implementation issue**

### - About time slice
-  At first, I didn't distinguish between usual timer interrupt situation and user yield situation. So the test result was quit different from situation(Compute and Yield). I thought some modification will be needed. Although specification says there is no gaming the scheduler situation, I distinguished timer interrupt situation with user yield situation. By modifying yield system call(It doesn't affect function's ability), only timer interrupt situation adds current process' time slice. In fact this situation is cumbersome. Xv6's minimal time clock is 10ms, so there is no way to mange such as 8ms, 3ms, etc... So if there are a lot of situation which yields at 7~9ms, my mlfq scheduler will not be quite accurate. Despite this problem(I thought this situation will be quite few, so I guess this situation doesn't affect average.), I thought this separation is in need.

### - Data structure for queue
- Simple is the Best! There is no reason to make additional arrays(queues). I added some attributes in proc structure, then uses existing ptable with added attributes.

# **Second step : Stride**
## **Overview**
**proc.c**
![stride](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/f1526e86c337a4fee1ed95fd20e36b96/stride.PNG)

## **Flow**
### 1. Initialize
- When cpu_set_share function is called, set current process' tickets, pass value(Initially 0), stride(This is set in stride_realloc function).
- Total tickets are the sum of existing processes' tickets.
- When total tickets are over 80, the next incoming process will be blocked!
- Stride = Total tickets / Process' tickets
- Stride is integer value.

### 2. Scheduling
- In scheduler function, first select reference pass value. This process is to choose the least pass value.
- When the least pass value is found, choose the selected process in existing ptable.
- Then switch to selected process.(Before switch, manage the process' pass value.)

### 3. Terminate
- When process is finished, it reaches exit function.
- You should manage total tickets by subtracting terminating process' tickets.
- Reset terminating process' tickets, stride, pass value.

## **Implementation issue**

### - Total tickets
- At first, I decide total tickets to some integer, such as 200. However if I decide total tickets to sum of existing processes' tickets, I thought this can be used in combining two scheduler. So I decide total tickets to sum of existing processes' tickets.

# **Third step : Combine**
## **Overview**
**Combine**
![combine](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/d9873cf360ded3e01eacb0ea516d4c5c/combine.PNG)

## **Flow**
- In deciding which scheduler to use, I used stride scheduler algorithm once again.
- MLFQ scheduler's tickets = 100 -  Stride scheduler's tickets
- Stride scheduler's tickets = total tickets in stride scheduler(Limitation : 80)
- **This means when Stride scheduler uses X% of CPU share, MLFQ scheduler uses 100 - X%.**
- MLFQ scheduler's stride = 100 / MLFQ scheduler's tickets
- Stride scheduler's stride = 100 / Stride scheduler's tickets
- In decide_scheduler function, find the least pass value(MLFQ scheduler's pass value or Stride scheduler's pass value), then run the chosen scheduler.

## **Implementation issue**
### - User's Decision
- You might think this combination flow is ridiculous. However I decided this combination after many considerations. I think Stride scheduler has more priority than MLFQ scheduler because Stride scheduler has user's input. When user think this process is very important, user inputs large number such as 70. This must implemented very soon, because user wants it. So you must first execute Stride scheduler. But also, there is situation that user input is only small number such as 20. This means user thinks this process is less important. When Stride scheduler has more priority than MLFQ scheduler in every case, this situation is very inefficient. To treat both two situation, I used Stride scheduler's total tickets as Stride scheduler's tickets. This represents the importance of process in Stride scheduler. And by using Stride Scheduling once again, you can treat both two cumbersome situations. When importance of Stride scheduler is small, MLFQ scheduler is executed frequently. When importance of Stride scheduler is large, Stride scheduler is executed frequently. This requires user's intention.