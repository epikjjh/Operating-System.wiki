# First Milestone : Basic LWP Operations
## Overview
![overview](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/bd2ac0c91fffb7fb0ecc3bda8ffa9ad8/overview.PNG)
## Implementation
#### First of all, I modified proc.h and types.h to implement basic LWP operations.
- proc.h

![proc_header](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/180c8f2c6cb0377abd0e112a81200f9c/proc_header.PNG)

- types.h

![type_header](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/3399a6842ca9f606162797c75a0ce363/type_header.PNG)

### 1. thread_create
-  In thread_create, I use fork and exec system call.
    1. Kernel stack
         - Fork system call use allocproc() to make kernel stack. Likewise, I use allocproc() to make thread's kernel stack.
         -  After making kernel stack, allocate thread's attributes : **tid, pid, parent, pgdir, value of trapframe, sz**
    2. User stack
         - Exec system call use allocuvm() to make user stack. Likewise, I use allocuvm() to make thread's user stack. Its size is PGSIZE(4096). Also reallocate thread and its parent's attributes : **sz**
         - I don't set guard page between stacks because their relation is not same of the data and stack region's relation.
         -  After making user stack, set the temporary storage in ustack. In ustack, given argument is stored.
         - Then using copyout(), move ustack's data in to user stack.
         - After moving out, allocate the thread's attributes : **eip, esp, state**
         - Save thread's ID in to given argument(thread).  

### 2. thread_exit
- Thread_exit is almost same as exit system call. Just delete the section that pass abandoned children to init. Because threads don't have any children. All threads have equal hierarchy.
- Add the code that saves given argument in to thread's ret_val. Thread's ret_val stores its return value.  

### 3. thread_join
- Thread_join is almost same as wait system call. Just replace the section that finds child process to the section that finds given thread.(Thread's ID is given by argument)
- In the section that cleans up child's memory, wait system call uses kfree() and freevm() to erase kernel stack and user space. However in thread_join, we must erase only kfree() because other threads(Including master thread. In this case, process) shares the deleted thread's user space. For this reason, I use deallocuvm() to erase only deleted thread's user stack. 
- Then save the deleted thread's return value in to given argument(thread).

## Result
- Test case performs well.
![test1](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/d57ba3f956f9dd5cfe40346dca562ea3/test1.PNG)
![test2](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/e178dc370b44b7483b42de0110a9b9e8/test2.PNG)

# Second Milestone : Interaction with other services in xv6  
## Implementation  

##### First of all, I modified thread memory model.
### Memory model overview
![Memory_model](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/d0e496eae099d8afc821df084d777b0f/Memory_model.PNG)
- proc.h![Proc](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/d9378665124827b722794ddaef4e2c5d/Proc.PNG)

##### I changed memory model design. Below is the specification.
1. As inspired by paging, I shared threads' field in advance. Max thread number is 10. (Because NPROC is 64, I think 10 is enough)
2. I added two attributes **std** and **tspace**. Attribute **std** points top location of process's stack. It means start point of thread stack. Attributes **tspace(Integer array)** saves created thread's location, so remap panic can be avoided.
3. **Process's sz** points top location of all threads' stack. It means start point of heap area. **Thread's sz** points top location of each thread stack. It will use when thread is going to be deallocated.

### Exit test
- Modifying exit system call was the hardest part. 
- **Exit system call**
    - When thread calls exit system call
         - Kill main process(Thread's parent)
         - Change thread's state to ZOMBIE.
    - When process calls exit system call 
        - Kill all threads that process has.
        - Change process's state to ZOMBIE.

- **Wait system call**
    - I added **garbage collecting feature** in wait system call. When wait system call is called by repeatedly(By init process[Init.c] or waiting parent process), wait system call finds orphan threads(whose parent's state is ZOMBIE) whose state is ZOMBIE. Then terminate thread's resources. We don't need to deallocate thread's user stack because later when main process(thread's parent) is going to be terminated, it will free its pgdir (Thread shares pgdir with main process, so user space of thread and process will be terminated together).
    - **Note that init process repeatedly calls wait system call.[In init.c]**

- Problem situation & solution
    - Exit test1
        - Exit test1 requires **termination when threads are in infinite loop.** 
        - When all threads are in infinite loop, main process calls exit system call. It will kill all threads, so termination will be successfully operated. 

    - Exit test2
        - Exit test2 requires **termination when process is in infinite loop.**
        - When main process is in infinite loop, threads call exit system call. It will kill main process, so termination will be successfully operated.

### Fork test
- **Fork system call**
    - When thread calls fork system call
        - In case of copyuvm for copying process state, I adjust copy size to main process's sz(Thread's parent). It will **copy whole main process's state not only calling thread's state.**
        - I adjust forked process's parent to thread so **thread can have child process.**

    - When process calls fork system call
        - Normal behavior

- Problem situation & solution
    - Fork test
        - Fork test requires normal behavior **when thread calls fork system call.**
        - When thread calls fork system call, fork and wait behavior will be successfully operated. 

### Exec test
- **Exec system call**
    - Existing exec system call frees old page directory after moving process to new page directory. However in thread situation, I need to think another way because threads are sharing page directory with main process. So when freeing page directory, existing other threads and main process will be terminated. This is not the expected behavior. At first, I copied page directory by using copyuvm. But considering memory efficiency, this way is not so good. Then I think new way to solve this problem. When thread calls exec system call, don't free old page directory. This way can save memory, and also save other threads and main process.

- Problem situation & solution
    - Exec test
        - Exec test requires normal behavior **when thread calls exec system call.**
        - When thread calls exec system call, behavior will be successfully operated. 

### Sbrk test
- **Sbrk system call**
    - By changing memory model design, dealing with sbrk is much simplified. For managing heap area, I use process's sz which points top location of whole threads and process stack. Heap area starts at this point. All I need to do is just change sys_sbrk and growproc just a little bit.

- Problem situation & solution
    - Sbrk test
        - Sbrk test requires normal behavior **when thread calls sbrk system call.**
        - When thread calls sbrk system call, behavior will be successfully operated. 

### Kill test
- **Kill system call**
    - As threads are sharing pid with process, there are two ways kill system call behaves(Kill process or Kill thread). However I managed each case when modifying exit system call, so I don't need to modify kill system call.
        - When kill process : kill all threads in exit system call.
        - When kill thread : kill main process which kill all threads after all.
- **Either way kills all threads and main process.**

- Problem situation & solution
    - Kill test
        - Kill test requires termination **when thread calls kill system call.**
        - When thread calls kill system call, termination of whole threads and process will be successfully operated. 

### Pipe test
- When creating thread, I opened file descriptor.(Like fork system call)

![fileopen](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/1ad948481413486cdd6d485caf2a569c/fileopen.PNG)
- In exit system call, I close all open files.

![fileclose](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/1f067cb6f77f749001130aaed26b62e8/fileclose.PNG)

- Problem situation & solution
    - Pipe test
        - Pipe test requires normal behavior **when thread calls read and write.**
        - When thread calls read and write, behavior will be successfully operated. 

### Sleep test
- Just sleep. It's piece of cake.

### Stride test
- In stride test1, I just give process's tickets and stride to threads.
- I don't implement this because of time limit.

## Result
- Except stride test2, test case performs well.

![result1](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/e5a1680cfc70923aa533ba78a6aea6df/result1.PNG)
![result2](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/2be8b6e8404f4e22bba1e8335b7f3eb1/result2.PNG)
![result3](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/5292af2a1b28f64bb36b07390d7f529c/result3.PNG)
![result4](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/3cc8d3b1eb7cfb217c9e66605c0807fe/result4.PNG)