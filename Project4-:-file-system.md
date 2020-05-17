# First Milestone : Basic LWP Operations
## Preknowledge
1. File system  
    - File system should access to the nonvolatile storage for data read, write, etc. Usually File system provides this feature by system call interface.
    - Most important role of file system is mapping logical area to physical area. In xv6, this is done by inode.

2. File
    - File is the abstraction of physical properties(Usually data, meta data) of its storage devices.
    - Files(logical area) are mapped by operating system(File system) onto physical area. This is done by using inode.
    - From user's perspective, a file is the smallest unit of logical area. Files may be free form, so the concept of a file is extremely general.

3. Inode
    - Inode is the key concept of mapping logical area to physical area.
    - Inode stores metadata, like attributes and disk block locations of the file's data.
    - Inode number indexes a table of inodes in a known location on the device. By using inode number, file system can access the inode contents.(Eventually to the file)

## Former xv6 inode
Former xv6 inode only uses direct and single indirect inode pointer. **Former xv6 inode has address array whose size is 13. First 12 is for direct pointer, and last one is for single indirect pointer.** Below screenshots show in-memory and on-disk inode structure.  

**In-memory [file.h]**

![inmemory](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/659f90ef63d683497d5e3fecfaa36263/inmemory.PNG)

**On-disk [fs.h]**

![ondisk](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/7055615192536823df1b9a26787588bc/ondisk.PNG)

- Direct  
    - In inode address array, **index 0 to 11** is used for direct pointer.

    - **Direct allocate**  
![allocate_d](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/57b8451e89581c067f2ff5179ecef389/allocate_d.PNG)

    - **Direct truncate**  
![truncate_d](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/2b7f81c28442909a393e0d145d1ff57a/truncate_d.PNG)

- Single Indirect  
    - In inode address array, **index 12** is used for single indirect pointer.

    - **Single indirect allocate**  
![allocate_si](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/e3f29e22435ea18072c8948d52a10a05/allocate_si.PNG)

    - **Single indirect truncate**  
![truncate_si](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/ce6a297c94e26281069c2c1d37966dd8/truncate_si.PNG)

- Total Size
    - In xv6, block size is defined to 512. Therefore **total size is 12*512(Direct pointer 12 * block size) + 128*512(Single indirect pointer 128 * block size) = 71680 Bytes.**

## Design
- Double Indirect
    - Our mission is to expand the maximum size a file can have. Test program requires at least 512*1024 Bytes. I designed double indirect by removing one direct pointer, and adding one double indirect pointer. By doing so I expect the maximum size that a file can have will be **11*512(Direct pointer 12 * block size) + 128*512(Single indirect pointer * block size) + 128*128*512(Double indirect pointer * block size) = 8459776 Bytes.** I think this will be enough for test case.

## Implementation
- First, I adjust direct pointer number from 12 to 11. Then I write codes for double indirect allocate & truncate by using codes for single indirect allocate & truncate. It is just adding one depth more. However **using brelse is a little bit cumbersome.** At first, I forgot using brelse and it resulted in lock holding problem.

- Allocate inode

![allocate_di](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/cf89dfc2fe0111d5146b1bbbdfcc808d/allocate_di.PNG)

- Truncate inode

![truncate_di](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/87ad245924cacab91c871a72e44f2594/truncate_di.PNG)

## Result
1. Create test  
![test1](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/5d629bd0be0e47cc1c0f0dd660d393a4/test1.PNG)
2. Read test  
![test2](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/a1268e4a751abede6426d2946f3d9b0c/test2.PNG)
3. Stress test  
![test3_1](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/733610610a560c408c48e9d8be598a61/test3_1.PNG)
![test3_2](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/aba43455007dd345c41175ec62713a3a/test3_2.PNG)
![test3_3](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/71cb63790e229cf728520b0427879d76/test3_3.PNG)
![test3_4](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/625367d96172a7d245bade4e13dc3bc1/test3_4.PNG)
![test3_5](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/c6f4d058c432802db3860a90fdaa0e97/test3_5.PNG)
![test3_6](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/c4908308eeeeef9dad5ebc399e5340db/test3_6.PNG)
![test3_7](https://hconnect.hanyang.ac.kr/2017_ELE3021_13066/2017_ELE3021_2015004248/uploads/436dc7ebf3c2ea24a7f8379bf4266dd4/test3_7.PNG)