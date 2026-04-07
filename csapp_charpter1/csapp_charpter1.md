[TOC]

# The life of Hello Pragram（C）

Step:Create,Compile,Run,Exit

## Compile

预处理：根据以#号开头的代码，修改程序，由hello.c生成hello.i（仍然为文本文件）

编译：由hello.i生成hello.s(汇编程序)

汇编：由hello.s翻译成机器指令，按固定规则打包生成可重定位目标文件hello.o

链接：将hello.o与其他文件如printf.o进行调整链接生成二进制可执行文件hello

## Run

### CPU结构（简）

![image-20250606141940452](CSAPP_charpter1.assets/image-20250606141940452.png)

Program Count（PC）：大小为一个字的存储区域，对于64位的机器，一个字为64bit，存放某一条指令的地址

Register file（寄存器堆）:一个临时存放数据的空间

Arithmatic/logic Unit（ALU）：进行算法运算

> 详细见charpter4

Main Memory：主存/内存，主要存放程序指令以及数据

Bus：总线，传送按字为单位的字节块

输入输出设备通过一个控制器/适配器与IO总线相连

### 实际过程

shell将键盘输入读入寄存器，处理器将去存入主存，将hello的数据与代码从disk复制到内存（使用DMA）

![image-20250606143401428](CSAPP_charpter1.assets/image-20250606143401428.png)

## 操作系统

所有应用程序对硬件的操作必须通过操作系统实现

![image-20250606143710099](CSAPP_charpter1.assets/image-20250606143710099.png)

引入抽象概念：

![image-20250606143758593](CSAPP_charpter1.assets/image-20250606143758593.png)

context：操作系统会跟踪进程运行中的所需要的所有状态信息，这些信息也称为context，如当前PC和寄存器中的值，内存的内容等

![image-20250606144529187](CSAPP_charpter1.assets/image-20250606144529187.png)

一个进程实际由多个线程（Thread）组成，每个线程都运行在进程的上下文中，共享代码和数据

虚拟内存：为每个进程提供假象，让每个进程以为自己在独自占用整个内存空间，每个进程看到的地址一样

> 可以联系到C中多个程序自己内部使用的变量的地址是独立

![image-20250606144601557](CSAPP_charpter1.assets/image-20250606144601557.png)

Linux：万物皆文件

## 网络通信

![image-20250606145032805](CSAPP_charpter1.assets/image-20250606145032805.png)

## Amdahl's Law

当我们对系统的某个部分加速时，其对系统整体性能的影响取决于该部分的重要性和加速程度

![image-20250606145142505](CSAPP_charpter1.assets/image-20250606145142505.png)

T_old表示加速前的时间，α表示可以加速部分的比例，k为性能提升比例，s为加速比

提升的手段：线程级并发，指令级并行，单指令、多数据并行

### 线程级并发

- ![image-20250606145718512](CSAPP_charpter1.assets/image-20250606145718512.png)

> CPU集成

- 超线程，有时称为同时多线程（simultaneous multi-threading), 是一项允许一个 CPU执行多个控制流的技术

	超线程的处理器可以在单个周期的基础上决定要执行哪一个线程。这使得 CPU 能够更好地利用它的处理资源（假设一个线程必须等到某些数据被装载到高速缓存中，那 CPU 就可以继续去执行另一个线程）

### 指令级并行

流水线技术

### 单指令、多数据并行（SIMD 并行）

允许一条指令产生多个可以并行执行的操作

多是为了提高处理影像、声音和视频数据应用的执行速度

![image-20250606150224506](CSAPP_charpter1.assets/image-20250606150224506.png)