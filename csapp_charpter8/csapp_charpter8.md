[TOC]

# 异常控制流

应用程序与操作系统的交互

把从一条PC到另一条PC转移的过程称为控制转移

最简单的控制流是一个平滑的序列，即相邻两条PC指向的指令在内存中也相邻

软件异常允许程序进行非本地跳转来响应错误

非本地跳转：违法通常的调用/返回栈规则的跳转

## 简介

![image-20250716201839442](csapp_charpter8.assets/image-20250716201839442.png)

系统为每一种异常都分配了唯一的异常编号

有些由处理器的设计者分配，如被0除，缺页，算数运算溢出

其他由操作系统内核设计者设计，如系统调用和外部IO设备信号

异常表是系统启动时，操作系统分配和初始化的一个跳转表，异常发生时会根据对应的异常编号查表跳转到对应异常处理函数

CPU内存在一个异常表基准寄存器

**与函数调用的不同：**

函数调用在跳转到目的地址之前，处理器首先将返回地址压入栈

处理异常时会把处理器的一些而外的状态压入栈中，用于重新开始执行被中断的状态

如果控制是从应用程序转移到系统内核中，所有的内容会被压入内核栈中，而不是用户栈中

异常处理程序运行在内核态，拥有超高权限

**异常处理的结果：**

异常处理程序将控制权交还给之前在运行的指令

将控制权转交给之前在运行的指令的下一条指令

终止程序

## 异常

包含**中断，陷阱，故障，终止**，其中中断是异步的（由外部的IO设备产生），其他的为同步（CPU执行当前指令的结果）

### 中断

e.g.用键盘时触发中断，将异常号（标识了引起当前异常的设备）发送至系统总线上，CPU执行完当前的指令后发现中断引脚变高后读取系统总线

### 陷阱（系统调用）

一种故意触发异常，是执行指令的结果

为用户程序和操作系统内核之间提供一个类似函数的接口

当应用程序需要读取文件或者创建新的进程是，需要向内核请求服务，这步通过处理器提供的特殊指令syscall，

### 故障

由错误情况引起，可能被故障处理程序修复

![image-20250716204303937](csapp_charpter8.assets/image-20250716204303937.png)

缺页异常.e.g 当前指令引用了一个虚拟地址，但是该地址对应的物理页面并不在内存中，需要从磁盘读取到内存

> 此时继续执行的指令是引起故障的指令，上面两个是下一条指令

### 终止

由不可恢复的致命错误导致，通常是硬件错误

### 相关知识

x86-64定义了256种异常类型

0-31号的异常由intel的架构师定义

32-255的异常由操作系统定义

![image-20250716204913742](csapp_charpter8.assets/image-20250716204913742.png)

0号异常在Linux shell中一般报告为浮点异常，13号（引用未定义的虚拟内存区域、试图写只读文本段等）为段错误

18号由硬件错误导致

**linux的系统调用（略）：**

![image-20250716205136247](csapp_charpter8.assets/image-20250716205136247.png)

前面整数为跳转表（不等于异常表）的偏移量

一般使用rax来作为系统调用号

![image-20250716205416266](csapp_charpter8.assets/image-20250716205416266.png)

> 对`write(1,"hello world",13)`的汇编

## 进程与上下文

### 进程

进程：正在执行的程序实例

在现代操作系统运行一个程序会好像我们的程序独占了整个处理器，其中的代码和数据好像是系统内存中的唯一对象

以上假象通过进程实现，这个 PC 值的序列被称为**逻辑控制流**，即逻辑流

e.g.一个运行3个进程的单核处理器

![image-20250716210606797](csapp_charpter8.assets/image-20250716210606797.png)

每个竖直的线表示一个进程的逻辑流的一部分，每个进程执行逻辑流中的一部分（时分复用）

把一个逻辑流的执行在时间上与另一个流重叠的情况称为并发流，两个流的执行被称为并发运行

进程A与B，C是并发运行的，不过B和C不是，因为C运行时，B已经结束

并行：两个进程在不同处理器核上同时运行

并发是交替运行的，并行是同时运行的

 ![image-20250716212223985](csapp_charpter8.assets/image-20250716212223985.png)

地址空间的低地址部分预留给应用程序，包括代码段，数据段，堆和栈，高地址留给系统内核

代码段总是从0x400000开始

linux的根目录下有一个/proc文件夹，用户程序可以读取，记录内核相关数据结构

### 上下文

为了限制应用程序执行某些特殊指令以及限制可以访问的地址空间范围

处理器一般通过控制寄存器的模式位来实现这些限制功能

当设置了进程的模式位后，进程运行在内核模式（超级用户模式），否则为用户模式，不允许执行特权指令，不允许直接引用内核区域的代码和数据，否则引起保护故障，被终止

特权指令：可以停止处理器，改变模式位以及发起一个IO操作等

**上下文：**内容重新启动一个被抢占的进程所需的状态，由一些对象的值组成

| 英文术语                       | 中文翻译         | 备注                              |
| ------------------------------ | ---------------- | --------------------------------- |
| general-purpose registers      | 通用寄存器       | 用于存储临时数据和地址            |
| floating-point registers       | 浮点寄存器       | 专用于浮点数运算的寄存器          |
| program counter                | 程序计数器       | 存储下一条指令的内存地址          |
| user's stack                   | 用户栈           | 用户态函数调用的栈空间            |
| status register                | 状态寄存器       | 存储处理器标志位（如溢出/零标志） |
| kernel's stack                 | 内核栈           | 内核态函数调用的专用栈空间        |
| various kernel data structures | 多种内核数据结构 | 如进程控制块、文件描述符表等      |

> 内核数据结构包括描述地址空间的页表，包含有关当前进程信息的进程表，包含进程已打开文件的信息表

进程调度：在进程执行的某些时刻，内核可以决定抢占当前进程，而后重新之前抢占的进程，由内核的调度器来执行

使用上下文机制将控制转到新的进程中

**上下文机制的三步：**保存当前进程的上下文，恢复之前被抢占的某个进程的上下文，将控制传递给这个新恢复的进程

> 将大象放进冰箱（bushi）

发生系统调用或者中断时可能发生上下文切换

![image-20250716214649350](csapp_charpter8.assets/image-20250716214649350.png)

## 进程的创建（fork函数）

在shell运行程序时，shell是父进程，可执行程序是子进程，父进程通过调用fork函数来创建一个新的可以运行的子进程

程序与进程：程序是代码与数据的集合，以段的形式存放在内存的地址空间中,进程是程序的具体实例

进程的状态（程序员角度）：运行（要么在CPU上被执行，要么终究会被内核调度执行），暂停（被挂起），终止

程序收到SIGSTOP，SIGSTP，SIGTTIN，SIGTTOU信号时被挂起，收到SIGCONT后继续

终止的原因：收到终止信号，从主函数返回，调用exit函数

```cpp
//fork的原型
#include <sys/types.h>
#include <unistd.h>
pid_t fork(void);//Linux中pid_t在types.h中定义为int
```

fork被调用一次会返回两次，一次返回给父进程子进程的pid，一次返回给新创建的子进程一个0

由于子进程的pid大于0,可以根据返回值来判断函数在哪个进程中运行

![image-20250716234000566](csapp_charpter8.assets/image-20250716234000566.png)

子进程虽然由父进程创建，但是二者是独立并发运行的，顺序的话不同系统可能不同

二者使用相同但是独立的地址空间，子进程继承了父进程的所有打开的文件

## 进程控制

### execve

程序在加载运行时还需要execve函数

```c
#include <unistd.h>  // UNIX 标准库

/**
 * @brief 执行程序文件
 * @param filename 要执行的文件路径
 * @param argv 参数数组 (以 NULL 结尾)
 * @param envp 环境变量数组 (以 NULL 结尾)
 * @return 执行成功时不返回，错误时返回 -1
 */
int execve(
    const char *filename,    // 执行文件的路径
    char *const argv[],      // 参数指针数组
    char *const envp[]       // 环境变量列表
);
```

argv解释：对应ls -lt /home/csapp有

![image-20250716235510998](csapp_charpter8.assets/image-20250716235510998.png)

 环境变量列表：

![image-20250716235556314](csapp_charpter8.assets/image-20250716235556314.png)

第七章中加载器加载可执行文件的过程中execve函数的作用就是调用加载器

在调用main函数之前，启动代码需要设置用户栈，并将控制传递给新程序的主函数

```c
int main(
   	int argc，
    char *const argv[], 
    char *const envp[]
);
```

![image-20250717000217836](csapp_charpter8.assets/image-20250717000217836.png)

> main函数执行时的用户栈

僵死进程：进程因为某种原因终止时，内核并不会立马把清除，进程被保存在已终止的状态中直到被父进程回收，仍在消耗系统的内存资源

如果一个父进程终止了，内核会安排 init 进程成为它的孤儿进程的养父

init进程的 PID 为 1，是在系统启动时由内核创建的，它不会终止，是所有进程的祖先

如果父进程没有回收它的僵死子进程就终止了，那么内核会安排 init 进程去回收它们。

### waitpid 

一个进程可以通过调用 waitpid 函数来等待它的子进程终止或者停止

```c
#include <sys/types.h> 
#include <sys/wait.h>
pid_t waitpid(
    pid_t pid,           // 目标子进程标识符
    int *statusp,        // 状态信息存储地址 (可为NULL)
    int options          // 等待行为控制标志
);
```

> 使用waitpid是因为有时父进程需要获取子进程的某些信息

成功时返回状态变化的子进程PID，无状态变化时返回0 (仅当WNOHANG指定时)，错误时返回-1并设置errno

pid 目标进程标识:
 *   = 0   - 等待进程ID等于pid的子进程
 *   = -1  - 等待任何子进程
 *   = 0   - 等待同一进程组中的任何子进程
 *   < -1  - 等待进程组ID等于|pid|的任何子进程

statusp 子进程退出状态存储位置，指向status

|   **宏名称**    |       **语法**        |       **功能描述**       |           **返回值**           |          **使用前提**          |
| :-------------: | :-------------------: | :----------------------: | :----------------------------: | :----------------------------: |
|  **WIFEXITED**  |  `WIFEXITED(status)`  |  检测子进程是否正常退出  | 非零值：正常退出 0：非正常退出 |               -                |
| **WIFSIGNALED** | `WIFSIGNALED(status)` | 检测子进程是否因信号终止 | 非零值：信号终止 0：非信号终止 |               -                |
| **WEXITSTATUS** | `WEXITSTATUS(status)` |  获取正常退出时的退出码  |         0-255 的退出码         |  需 `WIFEXITED(status)`返回真  |
|  **WTERMSIG**   |  `WTERMSIG(status)`   |  获取导致终止的信号编号  |    信号编号 (如 SIGKILL=9)     | 需 `WIFSIGNALED(status)`返回真 |
| **WIFSTOPPED**  | `WIFSTOPPED(status)`  |   检测子进程是否被暂停   |    非零值：被暂停 0：未暂停    |               -                |



## 信号

![image-20250821230612389](csapp_charpter8.assets/image-20250821230612389.png)

### 进程组

当用户按下Ctrl+C时，Shell会向整个进程组发送SIGINT信号，终止所有三个进程。

当进程加入现有进程组时，它的 PID 保持不变，但 PGID 变为目标进程组的ID

```c
#include <unistd.h>  
//getpgrp函数用于获取当前调用进程所属的进程组ID（PGID）。

pid_t getpgrp(void);
```

```c
#include <unistd.h>
//setpgid函数用于将指定进程加入到另一个现有的进程组中，或者创建一个新的进程组。
pid_t setpgrp(pid_t pid, pid_t pgid);
```

1.创建新进程组：一个进程可以通过调用 setpgid(0, 0)将自己设置为一个新进程组的组长（新PGID等于自己的PID）。

2.加入现有进程组：一个进程可以通过调用 setpgid(0, target_pgid)将自己加入到 ID 为 target_pgid的现有进程组中。也可以使用 setpgid(child_pid, target_pgid)来设置其子进程的进程组。

### 信号发送

/bin/kill 程序可以向另外的进程发送任意的信号

> **linux>** **/bin/kill** **-9** **15213 **发送信号 9(SIGKILL)给进程 15213
>
> **linux>** **/bin/kill** **-9** **-15213**发送一个 SIGKILL 信号给进程组 15213 中的每个进程

从键盘发送信号:

Unix shell 使用作业(job)这个抽象概念来表示为对一条命令行求值而创建的进程

在

任何时刻，至多只有一个前台作业和 0 个或多个后台作业

shdl 为每个作业创建一个独立的进程组。进程

组 ID 通常取自作业中父进程中的一个

用 **kill** 函数发送信号:

```c
#include <sys/types.h>
#include <signal.h>
int kill(pid_t pid, int sig);
```



如果 pid 大于零，那么 kill 函数发送信号号码 sig 给进程 pid

如果 pid 等于零，那么kill 发送信号 sig 给调用进程所在进程组中的每个进程，包括调用进程自己。

如果 pid小于零，kill发送信号 sig 给进程组 pid中的每个进程

用 **alarm** 函数发送信号:

进程可以通过调用 alarm 函数向它自己发送 SIGALRM 信号

```c
#include <unistd.h>
unsigned int alarm(unsigned int secs);
```

您提供的图片中包含以下文字内容：

------

alarm函数安排内核在secs秒后发送一个SIGALRM信号给调用进程。

如果secs是零，那么不会调度安排新的闹钟(alarm)。

在任何情况下，对alarm的调用都将取消任何待处理的(pending)闹钟，并且返回任何待处理的闹钟在被发送前还剩下的秒数(如果这次对alarm的调用没有取消它的话)；如果没有任何待处理的闹钟，就返回零。

### 接收信号

当内核把进程 P 从内核模式切换到用户模式时,它会检査进程的未被阻塞的待处理信号的集合(pending &~blocked)

如果这个集合为空（通常情况下）， 那么内核将控制传递到 P 的逻辑控制流中的下一条指令,然而，如果集合是非空的，那么内核选择集合中的某个信号K 通常是最小的），并且强制 P 接收信号 K 收到这个信号会触发进程采取某种行为。一旦进程完成了这个行为，那么控制就传递回的逻辑控制流中的下一条指令)

可能的信号处理行为：

![image-20250825164058683](csapp_charpter8.assets/image-20250825164058683.png)

> 转储内存：把代码和数据的内存镜像写到硬盘上

![image-20250825164320613](csapp_charpter8.assets/image-20250825164320613.png)

```c
#include <signal.h>
typedef void (*sighandler_t)(int);
sighandler_t signal(int signum, sighandler_t handler);
```



进程可以通过使用 signal 函数修改和信号相关联的默认行为

唯一的例外是 SIGSTOP 和 SIGKILL它们的默认行为是不能修改的

signal 函数可以通过下列三种方法之一来改变和信号 Signum 相关联的行为：

•如果 handler 是 SIG_IGN那么忽略类型为 signum 的信号。

•如果 handler 是 SIG_DFL那么类型为 signum 的信号行为恢复为默认行为。

•否则，handler 就是用户定义的函数的地址，这个函数被称为信号处理程序，只要进程接收到一个类型为 signum 的信号，就会调用这个程序。通过把处理程序的地址传递到 signal 函数从而改变默认行为，这叫做设置信号处理程序（installing the handler) 调用信号处理程序被称为捕获信号。执行信号处理程序被称为处理信号。

### 信号处理

当一个进程捕获了一个类型为k的信号时，会调用为信号k设置的处理程序，一个整数参数被设置为k。这个参数允许同一个处理函数捕获不同类型的信号

![image-20250825164549247](csapp_charpter8.assets/image-20250825164549247.png)

> 一个待处理信号最多只能被接收一次。内核为每个进程在 pending 位向量中维护着待处理信号的集合，而在 blocked 位向量中维护着被阻塞的信号集合。只要传送了一个类型为k的信号，内核就会设置 pending 中的第k位 ，而只要接收了一个类型为k的信号，内核就会清除 pending 中的第 k位。

![image-20250825165256949](csapp_charpter8.assets/image-20250825165256949.png)

> 信号处理程序可以被其他信号处理程序中断

### 阻塞和解除阻塞信号

**隐式阻塞机制**。内核默认阻塞任何当前处理程序正在处理信号类型的待处理的信号。

> 假设程序捕获了信号 s当前正在运行处理程序 S,如果发送给该进程另一个信号 s, 那么直到处理程序 **S** 返回，**s** 会变成待处理而没有被接收

**显式阻塞机制**。应用程序可以使用 **sigprocmask** 函数和它的辅助函数，明确地阻塞和解除阻塞选定的信号。

```c
#include <signal.h>
int sigprocmask(int how, const sigset_t *set, sigsetÿt *oldset);
int sigemptyset(sigset_t *set);
int sigfillset(sigset_t *set);
int sigaddset(sigset_t *set, int signum);
int sigdelset(sigset_t *set, int signum);
int sigismember(const sigset_t *set, int signum);
```

sigprocmask`函数改变当前阻塞的信号集合。具体的行为依赖于`how`的值:

`SIG_BLOCK`:把`set`中的信号添加到`blocked`中(`blocked=blocked|set`)。

`SIG_UNBLOCK`:从`blocked`中删除`set`中的信号(`blocked=blocked&~set`)。

`SIG_SETMASK`:`block=set`。

如果`oldset`非空，那么`blocked`位向量之前的值保存在`oldset`中。

使用下述函数对`set`信号集合进行操作:`sigemptyset`初始化`set`为空集合。`sigfillset`函数把每个信号都添加到`set`中。`sigaddset`函数把`signum`添加到`set`，`sigdelset`从`set`中删除`signum`，如果`signum`是`set`的成员，那么`sigismember`返回1，否则返回0。

### 编写信号处理程序

**处理程序要尽可能简单**

**在处理程序中只调用异步信号安全的函数**

| 函数名        | 函数名       | 函数名            | 函数名           |
| :------------ | :----------- | :---------------- | :--------------- |
| _Exit         | fexecve      | poll              | sigqueue         |
| _exit         | fork         | posix_trace_event | sigset           |
| abort         | fstat        | pselect           | sigsuspend       |
| accept        | fstatat      | raise             | sleep            |
| access        | fsync        | read              | sockatmark       |
| aio_error     | ftruncate    | readlink          | socket           |
| aio_return    | futimens     | readlinkat        | socketpair       |
| aio_suspend   | getegid      | recv              | stat             |
| alarm         | geteuid      | recvfrom          | symlink          |
| bind          | getgid       | recvmsg           | symlinkat        |
| cfgetispeed   | getgroups    | rename            | tcdrain          |
| cfgetospeed   | getpeasename | renameat          | tcflow           |
| cfsetispeed   | getgrp       | rmdir             | tcflush          |
| cfsetospeed   | getpid       | select            | tcgetattr        |
| chdir         | getppid      | sem_post          | tcgetpgrp        |
| chmod         | getsockname  | send              | tcsendbreak      |
| chown         | getsockopt   | sendmsg           | tcgetattr        |
| clock_gettime | getuid       | sendto            | tcsetgrp         |
| close         | kill         | setgid            | time             |
| connect       | link         | setpgid           | timer_getoverrun |
| creat         | linkat       | setsid            | timer_gettime    |
| dup           | listen       | setsockopt        | timer_settime    |
| dup2          | lseek        | setuid            | times            |
| execl         | lstat        | shutdown          | umask            |
| execle        | mkdir        | sigaction         | uname            |
| execv         | mkdirat      | sigaddset         | unlink           |
| execve        | mkfifo       | sigdelset         | unlinkat         |
| faccessat     | mkfifoat     | sigemptyset       | utime            |
| fchmod        | mknod        | sigfillset        | utimensat        |
| fchmodat      | mknodat      | sigismember       | utimes           |
| fchown        | open         | signal            | wait             |
| fchownat      | openat       | sigpause          | waitpid          |
| fcntl         | pause        | sigpending        | write            |
| fdatasync     | pipe         | sigprocmask       |                  |

>  *异步信号安全的函数*

信号处理程序中产生输出唯一安全的方法是使用 write 函数

**保存和恢复 errno**

许多 Linux 异步信号安全的函数都会在出错返回时设置 `errno`。在处理程序中调用这样的函数可能会干扰主程序中其他依赖于 `errno`的部分。解决方法是在进入处理程序时把 `errno`保存在一个局部变量中，在处理程序返回前恢复它。注意，只有在处理程序要返回时才有此必要。如果处理程序调用 `exit`终止该进程，那么就不需要这样做了。

 **阻塞所有的信号，保护对共享全局数据结构的访问**

如果处理程序和主程序或其他处理程序共享一个全局数据结构，那么在访问（读或者写）该数据结构时，你的处理程序和主程序应该暂时阻塞所有的信号。这条规则的原因是从主程序访问一个数据结构d通常需要一系列的指令，如果指令序列被访问d的处理程序中断，那么处理程序可能会发现d的状态不一致，得到不可预知的结果。在访问d时暂时阻塞信号保证了处理程序不会中断该指令序列。

**用volatile声明全局变量**

考虑一个处理程序和一个main函数，它们共享一个全局变量g。处理程序更新g，main周期性地读g。对于一个优化编译器而言，main中g的值看上去从来没有变化过，因此使用缓存在寄存器中g的副本来满足对g的每次引用是很安全的。如果这样，main函数可能永远都无法看到处理程序更新过的值。

可以用volatile类型限定符来定义一个变量，告诉编译器不要缓存这个变量

volatile限定符强迫编译器每次在代码中引用g时，都要从内存中读取g的值。一般来说，和其他所有共享数据结构一样，应该暂时阻塞信号，保护每次对全局变量的访问。

**用sig_atomic_t声明标志**

在常见的处理程序设计中，处理程序会写全局标志来记录收到了信号。主程序周期性地读这个标志，响应信号，再清除该标志。对于通过这种方式来共享的标志，C提供一种整型数据类型sig_atomic_t，对它的读和写保证会是原子的（不可中断的），因为可以用一条指令来实现它们：

```c
volatile sig_atomic_t flag;
```

因为它们是不可中断的，所以可以安全地读和写sig_atomic_t变量，而不需要暂时阻塞信号。注意，这里对原子性的保证只适用于单个的读和写，不适用于像`flag++`或`flag=flag+10`这样的更新，它们可能需要多条指令。

#### 正确的信号处理

信号的一个与直觉不符的方面是未处理的信号是不排队的。

因为 **pending** 位向量中每种类型的信号只对应有一位，所以每种类型最多只能有一个未处理的信号。

因此，如果两个类型k的信号发送给一个目的进程，而因为目的进程当前正在执行信号的处理程序，所以信号 6k被阻塞了，那么第二个信号就简单地被丢弃了；它不会排队。

**关键思想**是如果存在一个未处理的信号就表明至少有一个信号到达了。

***不可以用信号来对其他进程中发生的事件计数***

####  可移植的信号处理

Unix 信号处理的另一个缺陷在于不同的系统有不同的信号处理语义

**signal 函数的语义各有不同**。有些老的 Unix 系统在信号被处理程序捕获之后就把对信号 的反应恢复到默认值。在这些系统上，每次运行之后，处理程序必须调用 signal 函数，显式地重新设置它自己

**系统调用可以被中断**。像 read、write 和 acce_pt 这样的系统调用潜在地会阻塞进程一段较长的时间，称为慢速系统调用。

在某些较早版本的 Unix 系统中，当处理程序捕获到一个信号时，被中断的慢速系统调用在信号处理程序返回时不再继续，而是立即返回给用户一个错误条件，errno 设置为 EINTR在这些系统上，程序员必须手动重启被中断的系统调用的代码。

Posix 标准定义了 sigaction 函数，它允许用户在设置信号处理时，明确指定他们想要的信号处理语义。

```c
#include <signal.h>
int sigaction(int signum, struct sigaction *act,struct sigaction *oldact);
```

一个更简洁的方式，最初是由 W.Richard Stevens 提出的, 就是定义一个包装函数，称为Signal，它调用 sigaction

Signal 包装函数设置了一个信号处理程序，其信号处理语义如下

- 只有这个处理程序当前正在处理的那种类型的信号被阻塞。

- 和所有信号实现一样，信号不会排队等待。

- 只要可能，被中断的系统调用会自动重启。

- 一旦设置了信号处理程序，它就会一直保持，直到 Signal 带着 handler 参数为SIG_IGN 或者 SIG_DFL 被调用。

```c
handler_t *Signal(int signum, handler_t *handler)
{
    struct sigaction action, old_action;

    action.sa_handler = handler;
    sigemptyset(&action.sa_mask); /* Block sigs of type being handled */
    action.sa_flags = SA_RESTART; /* Restart syscalls if possible */

    if (sigaction(signum, &action, &old_action) < 0)
        unix_error("Signal error");
    return (old_action.sa_handler);
}
```

#### 同步流以避免讨厌的并发错误

如果子进程在父进程能够开始运行前就结束了，那么addjob 和 deletejob 会以错误的方式被调用

1.父进程 执行 Fork()，创建了一个子进程。

2.由于操作系统的调度策略，父进程可能被暂时挂起，而刚创建的子进程被优先调度运行。

3.子进程 迅速执行 Execve("/bin/date", ...)。/bin/date是一个很小的命令，执行极快，子进程几乎瞬间就执行完毕并终止。

4.子进程终止会向父进程发送 SIGCHLD信号。

5.此时，父进程还停留在 Fork()之后、Sigprocmask(SIG_BLOCK, ...)之前的那条缝隙里！它还没来得及阻塞信号，也还没来得及调用 addjob(pid)将子进程添加到作业列表。

6.内核看到有 SIGCHLD信号待处理，而父进程没有阻塞该信号，于是中断父进程当前的控制流，转而调用信号处理程序 handler。

7.信号处理程序 handler开始工作：
它调用 waitpid，成功回收了那个已经终止的子进程。
它阻塞所有信号，调用 deletejob(pid)，试图从作业列表中删除这个子进程。
然而，问题是父进程根本还没调用 addjob！ 作业列表里根本没有这个 pid的记录。deletejob函数可能会因此出错（例如，找不到要删除的项），或者导致作业列表处于一个不一致的状态。

8.信号处理程序返回。

9.被中断的父进程继续执行：
它现在才开始阻塞信号，调用 addjob(pid)，将一个早已终止且已被回收的子进程添加到作业列表中。
这导致作业列表中永远留下了一个无效的条目，因为不会再有为这个 PID 发送的 SIGCHLD信号来触发 deletejob了。



通过 在调用 **fork** 之前，阻塞**SIGCHLD** 信号，然后在调用 **addjob** 之后取消阻塞这些信号，我们保证了在子进程被添加到作业列表中之后回收该子进程。

注意，子进程继承了它们父进程的被阻塞集合，所以必须在调用 **execve** 之前，小心地解除子进程中阻塞的 **SIGCHLD** 信号

#### 显式地等待信号

父进程设置 SIGINT 和 SIGCHLD 的处理程序，然后在系统上运行程序进入一个无限循环。

它阻塞 **SIGCHLD** 信号，避免 父进程和子进程之间的竞争。

创建了子进程之后，把 **pid** 重置为 0, 取消阻塞 SIGCHLD, 然后以循环的方

式等待 **Pid** 变为非零。

子进程终止后，处理程序回收它，把它非零的 **PID** 赋值给全局 **pid**变量。这会终止循环，父进程继续其他的工作，然后开始下一次迭代

当这段代码正确执行的时候，循环在浪费处理器资源。在循环体内插入pause修补这个问题，不过，这段代码有很严重的竞争条件：

如果在 **while** 测试后和 **pause** 之前收到**SIGCHLD** 信号，**pause** 会永远睡眠。另一个选择是用 **sleep** 替换 pause（它太慢了）

***合适的解决方法是使用 sigsuspend***

```c
#include <signal.h>
int sigsuspend(const sigset_t *mask);
```

**Sigsuspend** 函数等价于下述代码的原子的（不可中断的）版本:

```c
sigprocmask(SIG_SETMASK, &mask, &prev); 
pause(); 
sigprocmask(SIG_SETMASK, &prev, NULL);
```

sigsuspend 函数暂时用 mask 替换当前的阻塞集合，然后挂起该进程，直到收到一个信号，其行为要么是运行一个处理程序，要么是终止该进程。如果它的行为是终止，那么该进程不从 **sigsuspend** 返回就直接终止。

如果它的行为是运行一个处理程序，那么**sigsuspend** 从处理程序返回，恢复调用 **sigsuspend** 时原有的阻塞集合。

原子属性保证对 **sigprocmask**和 **pause**的调用总是一起发生的，不会被中断。这样就消除了潜在的竞争

## 非本地跳转

C 语言提供了一种用户级异常控制流形式，称为非本地跳转（nonlocal jump), 它将控制直接从一个函数转移到另一个当前正在执行的函数，而不需要经过正常的调用-返回序列。非本地跳转是通过 **setjmp** 和 **longjmp** 函数来提供的

> **`goto`(本地跳转)**：它的权力非常有限，只能在你当前所在的函数里蹦跶。你不能用 `goto`从一个函数跳转到另一个函数里的标签

```c
#include <setjmp.h>
int setjmp(jmp_buf env);
int sigsetjmp(sigjmp_buf env, int savesigs);
void longjmp(jmp_buf env, int retval);
void siglongjmp(sigjmp_buf env, int retval);
```

**setjmp** 函数在 **env** 缓冲区中保存当前调用环境，以供后面的 **longjmp** 使用，并返回0。 调用环境包括程序计数器、栈指针和通用目的寄存器。

> **setjmp** 返回的值不能被赋值给变量，不过它可以安全地用在 **switch** 或条件语句的测试中

**longjmp** 函数从 **env** 缓冲区中恢复调用环境，然后触发一个从最近一次初始化**env**的 **setjmp** 调用的返回。然后 **setjmp** 返回，并带有非零的返回值 retval

setjmp函数只被调用一次，但返回多次：一次是当第一次调用setjmp，而调用环境保存在缓冲区env中时，一次是为每个相应的longjmp调用。另一方面，longjmp函数被调用一次，但从不返回。

非本地跳转的一个重要应用就是允许从一个深层嵌套的函数调用中立即返回，通常是由检测到某个错误情况引起的。如果在一个深层嵌套的函数调用中发现了一个错误情况，我们可以使用非本地跳转直接返回到一个普通的本地化的错误处理程序，而不是费力地解开调用栈。

**longjmp** 允许它跳过所有中间调用的特性可能产生意外的后果,可能导致内存泄露等问题

为了避免竞争，必须在调用了 **sigsetjmp** 之后再设置处理程序

否则，就会冒在初始调用 **sigsetjmp** 为 **siglongjmp** 设置调用环境之前运行处理程序的风险

> **sigsetjmp** 和 **siglongjmp** 函数不在异步信号安全的函数之列