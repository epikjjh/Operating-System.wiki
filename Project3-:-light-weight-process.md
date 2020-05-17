# First Milestone : Basic LWP Operations
## **Preknowledge** 
#### What is a Thread?  
   - **"A Thread is defined as an independent stream of instructions that can be scheduled to run as such by the operating system."** So far, we use process model in xv6. However using thread model in xv6 has a lot of benefits. First of all what is a thread?
   - Threads use and exist within a process resources, but they have their own flow of control : 
       1. Stack pointer
       2. Registers
       3. Scheduling properties ex) stride, priority
       4. Thread specific data. ex) return value  
   - So, Threads are able to be scheduled by the operating system and run as independent entities largely and share process's resources.  

#### Pthread?
   - Pthread is abbreviation of Posix thread. At first time, hardware vendors have implemented their own proprietary versions of threads. For this reason, thread implementations differed substantially, making difficult for programmers to develop thread applications.
   - This is why a standardized programming interface was required, and its name is POSIX standard.

#### Process vs thread
   1. Parallel Programming  
    - Thread model can share task while process model can't. For this reason, thread model is more efficient in parallel programming.

   2. Light weight
    - Below picture shows benchmark
![Light_weight](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/98760b1a3dac48a439d59d18ea469509/Light_weight.PNG)  

   3. Efficient Communications/Data Excanhge
    - Below picture shows benchmark
![Exchange](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/7004a8638e7290991842e6ad04ad3530/Exchange.PNG)  

#### Pthread APIs
 - In First Milestone, I'll implement basic LWP operations. Although there are so many pthread APIs, I'll introduce basic pthread APIs.
    1. pthread_create
         - **Create a new thread.**
         - int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *), void *arg)
    2. pthread_exit
         - **Terminates the thread. Returns call in thread start function is implicit call of pthread_exit().**
         - void pthread_exit(void *ret_val)
    3. pthread_join
         - **Waits for the termination of a specific thread. Returns immediately if the target thread already terminated.**
         - int pthread_join(pthread_t *thread, void **ret_val)

## **Implementation(Abstraction Level)**

### Basic LWP Operations
1. Create
    - int thread_create(thread_t *thread, void *(*start_routine)(void *), void *arg)
    - I'll use **fork, exec system call** in xv6.

2. Exit
    - void thread_exit(void *retval)
    - I'll use **exit system call** in xv6.

3. Join
    - int thread_join(thread_t thread, void **retval)
    - I'll use **wait system call** in xv6.

# Second Milestone : Interaction with other services in xv6  
## **Implementation(Abstraction Level)**
1. Exit
    - When thread calls exit system call, all threads in main thread (or process) should be terminated as well as main thread (or process).
    - Note that all threads' resources should be cleaned up, so kernel can reuse it.
    - I'll **modify exit and wait system call** in xv6. 

2. Fork
    - When thread calls fork system call, thread can have a child process.
    - Parent(thread) should be able to wait child(process).
    - I'll **modify fork system call** in xv6. Also note exit and wait system call

3. Exec
    - When thread calls exec system call, the resources of other threads should be protected. Because threads are sharing their resources.
    - I'll **modify exec system call** in xv6.

4. Sbrk
    - When thread calls sbrk system call, memory area must be allocated normally.
    - I'll **modify sbrk system call and growproc() function** in xv6. Also rethink about memory model.

5. Kill
    - When thread calls kill system call, all threads and main thread(or process) should be terminated.
    - Note **kill and exit system call** in xv6.

6. Pipe
    - All threads must share a pipe and when reading or writing and data should be synchronized and not be duplicated.
    - Note **thread create and thread join function** in xv6.

7. Sleep
    - When thread calls sleep system call, only the requested thread should be in the sleeping state for a requested time. If a thread is terminated, sleeping thread also has to be terminated.
    - Note **exit system call** in xv6.

#### Reference : https://computing.llnl.gov/tutorials/pthreads