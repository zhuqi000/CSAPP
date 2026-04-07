[toc]

# 链接

大型程序构造时时常遇到缺少库文件或者库文件版本不兼容导致的链接错误

## 编译器驱动程序

![image-20250708235754815](csapp_charpter7.assets/image-20250708235754815.png)

cpp:c preprocessor C预处理器`cpp -o main.i main.c`

cc:c compiler C编译器`cc -S -o main.s main.i`

> -S表示进行编译，不进行汇编与链接操作

as：assembler汇编器`as -o main.o main.s`

> .o可重定位目标文件

ld：linker链接器`ld -static -o prog main.o sum.o`

> -static表示采用静态链接的方式
>
> 实际上还会用到很多其他文件，但ld自动调用了

prog的运行是通过操作系统中的加载器函数实现的

![image-20250709000616874](csapp_charpter7.assets/image-20250709000616874.png)

## 可重定位目标文件

包含3部分：ELF heaer，Sections，Section header table

![image-20250709000903442](csapp_charpter7.assets/image-20250709000903442.png)

`readelf -h main.o`可以用于查看elf的相关内容，`-h`表示只显示header的信息

```c
int main()
{
    int a=0;
    return 1;
}
```

```powershell
PS D:\desktop\mess\test> clang -c test.c -o test.o -target x86_64-linux-gnu
PS D:\desktop\mess\test> readelf -h test.o
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              REL (Relocatable file)# 说明是可重定向文件
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x0
  Start of program headers:          0 (bytes into file)
  Start of section headers:          384 (bytes into file)## 对应起始位置
  Flags:                             0x0
  Size of this header:               64 (bytes)# 长度
  Size of program headers:           0 (bytes)
  Number of program headers:         0
  Size of section headers:           64 (bytes)# 对应表项大小
  Number of section headers:         9 # 对应表项数目
  Section header string table index: 1
  PS D:\desktop\mess\test> wc test.o   # 查看大小，与上方的信息对应
  0  10 960 test.o
```

> gcc在Windows 平台默认生成的目标文件格式是 COFF/PE 格式，不是 ELF 格式,改使用clang

![image-20250709002451969](csapp_charpter7.assets/image-20250709002451969.png)

魔数：用于确定文件类型，os在加载可执行文件时会确认魔数是否正确

> 第七个字节表示版本号

section headers table 用于描述不同section属性

```powershell
PS D:\desktop\mess\test> readelf -S test.o
There are 9 section headers, starting at offset 0x180:

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
  [ 0]                   NULL             0000000000000000  00000000
       0000000000000000  0000000000000000           0     0     0
  [ 1] .strtab           STRTAB           0000000000000000  00000120
       0000000000000059  0000000000000000           0     0     1
  [ 2] .text             PROGBITS         0000000000000000  00000040
       0000000000000019  0000000000000000  AX       0     0     16
  [ 3] .comment          PROGBITS         0000000000000000  00000059
       0000000000000016  0000000000000001  MS       0     0     1
  [ 4] .note.GNU-stack   PROGBITS         0000000000000000  0000006f
       0000000000000000  0000000000000000           0     0     1
  [ 5] .eh_frame         X86_64_UNWIND    0000000000000000  00000070
       0000000000000038  0000000000000000   A       0     0     8
  [ 6] .rela.eh_frame    RELA             0000000000000000  00000108
       0000000000000018  0000000000000018   I       8     5     8
  [ 7] .llvm_addrsig     LOOS+0xfff4c03   0000000000000000  00000120
       0000000000000000  0000000000000000   E       8     0     1
  [ 8] .symtab           SYMTAB           0000000000000000  000000a8
       0000000000000060  0000000000000018           1     3     8
Key to Flags:
  W (write), A (alloc), X (execute), M (merge), S (strings), I (info),
  L (link order), O (extra OS processing required), G (group), T (TLS),
  C (compressed), x (unknown), o (OS specific), E (exclude),
  D (mbind), l (large), p (processor specific)
```

`.text`中存放的是编译出来的机器代码，可以使用``objdump`进行反汇编

`.data`用于存放已经初始化的全局变量和静态变量的值

`.bss`中存放了未初始化的全局变量和静态变量（包括被初始化为0的变量）

> 实际不占用空间，仅是一个占位符

`.rodata`用于存放只读数据（如printf的格式串和switch的跳转表）

![image-20250709004332384](csapp_charpter7.assets/image-20250709004332384.png)

> 大体上的一致

## 符号与符号表

| Section   | Introduction                                       |
| --------- | -------------------------------------------------- |
| .comment  | 存放的是编译器的版本信息                           |
| .symtab   | Symbol Table，符号表                               |
| .rel.text | Relocation Table，重定位表                         |
| .debug    | 调试信息                                           |
| .line     | 原始C程序的行号和.text section中机器指令之间的映射 |
| .strtab   | String Table，字符串表                             |

```c
int g;
int main()
{
    static int s=2;
    int a=0;
    return 1;
}
```

```powershell
PS D:\desktop\mess\test> readelf -s test.o

Symbol table '.symtab' contains 6 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND
     1: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS test.c
     2: 0000000000000000     0 SECTION LOCAL  DEFAULT    2 .text
     3: 0000000000000000     4 OBJECT  LOCAL  DEFAULT    3 main.s
     4: 0000000000000000    25 FUNC    GLOBAL DEFAULT    2 main
     5: 0000000000000000     4 OBJECT  GLOBAL DEFAULT    4 g
```

| 字段名 | 说明                                                         |
| ------ | ------------------------------------------------------------ |
| Num    | 符号的序号（从0开始计数）                                    |
| Value  | 符号的值（内存地址/偏移量，具体含义取决于符号类型）          |
| Size   | 符号对应对象的大小（以字节为单位）                           |
| Type   | 符号类型（如：NOTYPE, OBJECT, FUNC, SECTION, FILE等）        |
| Bind   | 绑定类型（LOCAL局部符号 / GLOBAL全局符号 / WEAK弱引用）      |
| Vis    | 可见性（DEFAULT默认 / HIDDEN隐藏 / INTERNAL内部 / PROTECTED保护） |
| Ndx    | 所属section索引（ABS表示绝对符号，UND表示未定义符号）        |
| Name   | 符号名称字符串（在.strtab中的偏移量）                        |

| Type 值  | ELF 宏定义       | 说明                                                         |
| -------- | ---------------- | ------------------------------------------------------------ |
| **0**    | `NOTYPE`         | 未指定类型（常见于未定义的全局符号）                         |
| **1**    | `OBJECT`         | 符号关联数据对象（如全局变量/静态变量）                      |
| **2**    | `FUNC`           | 符号关联函数/可执行代码（如函数入口点）                      |
| **3**    | `SECTION`        | 符号关联某个 section（用于重定位）                           |
| **4**    | `FILE`           | 符号表示源文件名（通常为 LOCAL 绑定）                        |
| **5-10** | `COMMON`/`TLS`等 | 特殊类型（COMMON 表示未初始化全局变量，TLS 表示线程局部存储） |

| Ndx 值 |                            说明                             |
| :----: | :---------------------------------------------------------: |
|   0    |              `UND`：未定义的符号（如外部引用）              |
| 1~0xFF | 对应 section 的索引（可通过 `readelf -S` 查看具体 section） |
| 0xFFF1 |             `ABS`：绝对值符号（不随重定位改变）             |
| 0xFFF2 |           `COM`：未初始化的全局变量（COMMON 块）            |

`.bss`中存放了未初始化的全局变量和静态变量（包括被初始化为0的变量）

`COMMON` 中存放未初始化的全局变量

静态变量的name末尾会加入一个标识号，用于防止冲突

|     符号类型      |              说明              |              关键特性               |
| :---------------: | :----------------------------: | :---------------------------------: |
|  Global Symbols   |  全局符号（全局变量，函数等）  | 可被其他目标文件引用（Bind=GLOBAL） |
| Externals Symbols | 外部符号（extern变量，函数等） |       Ndx=UND（需链接时解析）       |
|   Local Symbols   |      局部符号（static等）      |    Bind=LOCAL（仅当前文件可见）     |

## 符号解析与静态库

当编译器遇到一个不是在当前模块中定义的符号时，它会假设该符号在其他模块中定义

当链接器找不到对应的符号时会报错

强符号：函数和已初始化的全局变量

弱符号：未初始化的全局变量

同名同属性符号引发错误，同名异属性符号引发警告（强符号覆盖弱符号）

可能引发的严重错误：

![image-20250709234603827](csapp_charpter7.assets/image-20250709234603827.png)

> 可以在编译时添加 -fno-common选项，当遇到多重定义的全局符号时，会触发一个错误
>
> -werror选项会把所有警告变为错误

`.archive`：一种命名为存档的特殊文件格式，后缀为.a，是一组可重定向目标文件的集合

如`printf ` 、`atoi`等函数就在`libc.a` 中

可以使用ar命令进行解压.a文件和构造.a文件

![image-20250709235455261](csapp_charpter7.assets/image-20250709235455261.png)

## 静态库的解析

ld总是会将libc.a传入，所以不需要显式说明（默认在最后）

链接器维护的集合（初始为空）：

E：可重定位目标文件

U：引用了但是尚未定义的符号

D：用于存放已定义的符号

对于命令行输入的每一个文件，ld会判断其为目标文件还是静态库文件

若为目标文件：加入E中，修改U和D

若为静态库文件：尝试寻找U中的符号，若找到，将其从U转移到E，同时修改D，结束后，不包含在E中的文件被简单丢弃

若结束时U非空，报错，为空，整合E形成可执行文件

> 使用静态链接时命令行中的文件顺序十分重要

![image-20250710000839384](csapp_charpter7.assets/image-20250710000839384.png)

> case2也可以将两个.a文件合并成一个文件

## 重定位

整合E形成可执行文件的过程，指在程序加载时将模块的代码/数据映射到内存地址的过程

包括：重定位节和符号定义，重定义符号引用

将E中所有.o文件相同类型的section合并为一个section

修改对符号的引用，使之指向正确的运行位置（如对func的引用），此步依赖可重定位条目的数据结构

重定位条目:当汇编器遇到位置不确定的符号引用时产生，用于告知链接器在合成可执行文件时如何修改这个引用，关于代码的位于`.rel.text`中，已初始化数据的重定位条目放在`.rel.data`

![image-20250710001827578](csapp_charpter7.assets/image-20250710001827578.png)

`offset`:表示将被修改的引用的节偏移量

链接器根据重定位类型`type`（共32种）来修改新的引用，`symbol`表示被修改引用的符号名

`addend`为常数，一些类型的重定位需要其对被修改应用的值做偏移调整

在重定位之前，紧跟在操作码之后的内容被编译器填充为0

> 操作码（**Opcode**，全称 **Operation Code**）是机器指令的一部分，用于告诉 CPU 执行什么操作，就是汇编代码的二进制格式

### 重定位相对引用

![image-20250710003140915](csapp_charpter7.assets/image-20250710003140915.png)

> 重定位条目和指令实际上存放在目标文件的不同节中。为了方便，**OBJDUMP** 工具把它们显示在一起

![image-20250710003838569](csapp_charpter7.assets/image-20250710003838569.png)

> 冒号前的数字为偏移值
>
> `call` 指令的偏移量是相对于下一条指令计算
>
> 由于链接器直接修改的是 `call` 指令中的 **4字节偏移量字段**（从 `0x4004df` 开始），而该字段的地址是 `当前指令地址 + 1`（即 `0x4004df`），因此需要补偿 **4字节**
>
> `call` 指令占 5 字节（`e8 05 00 00 00`），CPU 的 PC（程序计数器）在执行时已指向下一条指令（`0x4004e3`），因此偏移量需补偿指令长度
>
> 求0x5的过程实际为求两个地址之间的相对位置

目标地址 = 当前指令地址 + 指令长度 + 偏移量= 0x4004de + 5 + 0x5 = 0x4004e8（即 sum 的地址）=PC+偏移量

对于call指令而言，其PC为下一条指令地址，为了后续进行ret操作使用

### 重定位绝对引用

![image-20250710005324774](csapp_charpter7.assets/image-20250710005324774.png)

![image-20250710010237701](csapp_charpter7.assets/image-20250710010237701.png)

> x86使用小端法存储，所以操作数处的字节逆序

## 可执行文件

![image-20250710201259995](csapp_charpter7.assets/image-20250710201259995.png)

`ELF heade`r中包含了文件的总体格式，包括程序的入口.i.e程序运行时要执行的第一条指令的入口

`.init`包含了一个init函数，程序的初始化代码会调用这个函数进行初始化

### 段头部表的内容

![image-20250710202149437](csapp_charpter7.assets/image-20250710202149437.png)

描述了代码段，数据段与内存的映射关系

`flags` 标志标明3个权限rwx

`off` 表示在可执行文件中的偏移量

vaddr（Virtual Address，虚拟地址）：程序运行时在 进程虚拟地址空间 中的内存地址

paddr（Physical Address，物理地址）：据实际存储在 **物理内存（RAM）** 中的地址

`filesz` 表示该段在磁盘上的可执行文件中实际占用的字节数

`memsz`（ 内存大小）：该段加载到内存后实际占用的字节数（运行时所需空间）

`align`  是程序头部中指定的对齐，2**21表示2的21次方

> 若 `filesz < memsz`，说明磁盘文件**未完全覆盖**该段所需内存（常见于未初始化的全局变量）
>
> 若 `memsz < filesz`，非法情况（运行时内存不足加载）
>
> 第二段总的内存大小为 0x230 字节，用从目标文件中偏移 0xdf8 处开始的.data节中的 0x228 个字节初始化。该段中剩下的 8 个字节对应于运行时将被初始化为 0 的 .bss 数据

 对于任何段 ，链接器必须选择一个起始地址 vaddr, 使得

![image-20250710203317909](csapp_charpter7.assets/image-20250710203317909.png)

所有的Linux程序都可以通过调用execve函数来调用加载器

加载：将程序从磁盘复制到内存并运行

在Linux x86-64的系统中，代码段总是从地址0x400000处开始

![image-20250710214039189](csapp_charpter7.assets/image-20250710214039189.png)

相对位置不变(地址随机化的结果)

程序的入口：_start函数处，在系统目标文件ctrl.o中定义

_start函数调用系统启动函数__libc_start_main,位于libc.so中

__libc_start_main调用main函数

main的返回值由__libc_start_main处理

## 动态链接共享库(.so)

静态库需要定期维护和更新

几乎每个c程序都需要标准IO函数，使用静态库会把相关函数复制到每一个代码段中

windows中共享库以dll结尾

动态链接：共享库在被运行或加载时可以被加载到任意的内存地址，还可和内存中的一个程序链接起来

```bash
linux> gcc -shared -fpic -o libvector.so addvec.c mulvec.c
```

-share表示创建一个共享的目标文件

-fpic表示生成一个位置无关的代码

使用动态库构建代码时，仅复制了符号表和一些重定位信息

当程序运行时，加载器会发现可执行程序prog2中存在一个.interp的section，包含动态链接器的路径名

> 动态链接器本身也是一个共享目标文件

过程：先将程序中的动态库重定位到内存中，再将程序中由动态库定义的符号重定义

> 此时应用程序中的共享库在内存中的位置确定，运行过程中不会改变

> 以上为应用程序被加载完但是还没被执行的情况

应用程序还可能在它运行时要求动态链接器加载和链接某个共享库，无须在编译时链接

![image-20250710220050415](csapp_charpter7.assets/image-20250710220050415.png)

> 第一个也被称为热更新，即使用者用新的共享库替换旧的共享库

二的实现：将生成动态内容的函数打包在共享库中，函数一直缓存在服务器的地址空间中，仅需一个简单的函数调用就可回应请求

### 运行时加载和链接共享库

**Linux** 系统为动态链接器提供了一个简单的接口，允许应用程序在运行时加载和链接共享库

```c
#include <dlfcn.h>
void *dlopen(const char *filename, int flag);
// 返回：若成功则为指向句柄的指针，若出错则为NULL。
```

**句柄（Handle）** 是指向操作系统内部 **资源管理表的唯一索引**，是**资源的访问令牌**

> **是资源访问的中间层，隔离了用户代码与系统实现的变化**

**flag** 参数必须要么包括 RTLD_NOW, 该标志告诉链接器立即解析对外部符号的引用

要么包括 RTLD_LAZY 标志，该标志指示链接器推迟符号解析直到执行来自库中的代码，一直到共享库中的代码执行

这两个值中的任意一个都可以和 RTLD_GLOBAL 标志取或

当使用 `RTLD_GLOBAL`模式动态加载共享库时，该库中的**全局符号会被加入全局符号表**，后续所有动态库（包括之后用 `dlopen`加载的库）都能**直接使用这些符号**

如果当前可执行文件是带**-rdynamic** 选项编译的，那么对符号解析而言它的全局符号也是可用的

```c
#include <dlfcn.h>
void *dlsym(void *handle, char *symbol);
// 返回：若成功则为指向符号的指针，若出错则为NULL。
```

dlsym 函数的输人是一个指向前面已经打开了的共享库的句柄和一个 symbol 名字

```c
#include <dlfcn.h>

int dlclose(void *handle);

// 返回：若成功则为0，若出错则为-1。
```

如果没有其他共享库还在使用这个共享库，dlclose 函数就卸载该共享库

## 位置无关代码

解决多个进程是如何共享程序的一个副本的问题

粗暴的解决方法：一种方法是给每个共享库分配一个事先预备的专用的地址空间片，然后要求加载器总是在这个地址加载共享库

**问题：**

对地址空间的使用效率不高，因为即使一个进程不使用这个库，那部分空间还是会被分配出来

必须保证没有片会重叠

每次当一个库修改了之后，我们必须确认已分配给它的片还适合它的大小

解决方法：无限多个进程可以共享一个共享模块的代码段的单一副本。（当然，每个进程仍然会有它自己的读/写数据块。）

可以加载而无需重定位的代码称为位置无关代码**（Position-Independent Code, PIC)**

对 GCC 使用-fpic 选项指示 GNU 编译系统生成 PIC 代码。共享库的编译**必须总是**使用该选项

> 在 x86_64 系统中，对同一个目标模块中符号的引用不需要特殊处理使之成为PIC

可以用 PC 相对寻址来编译这些引用，构造目标文件时由静态链接器重定位

### PIC 数据引用

原理：无论在内存中的何处加载一个目标模块（包括共享目标模块）， 数据段与代码段的距离总是保持不变

因此，代码段中任何指令和数据段中任何变量之间的距离都是一个运行时常量，与代码段和数据段的绝对内存位置是无关的

在数据段开始的地方创建全局偏移量表（Global Offset Table, GOT)

在 GOT 中，每个被这个目标模块引用的全局数据目标(过程或全局变量）都有一个 8 字节条目

编译器还为 GOT 中 每个条目生成一个重定位记录

在加载时，动态链接器会重定位 GOT 中的每个条目，使得它包含目标的正确的绝对地址

每个引用全局目标的目标模块都有自己的 GOT

编译器可以利用代码段和数据段之间不变的距离，产生对符号的直接 PC 相对引用，并增加一个重定位，让链接器在构造这个共享模块时解析它

如果 addcnt 是由另一个共享模块定义的，那么就需要通过 GOT 进行间接访问

在这里，编译器选择采用最通用的解决方案，为所有的引用使用 GOT

|   **条目类型**   |            内存存储内容            |
| :--------------: | :--------------------------------: |
| **外部函数引用** |    动态库函数的**实际内存地址**    |
| **全局变量地址** |    跨模块全局变量的**绝对地址**    |
|  **特殊保留项**  | `动态链接器内部数据`（如模块ID等） |

### **PIC** 函数调用

假设程序调用一个由共享库定义的函数。编译器没有办法预测这个函数的运行时地址,因为定义它的共享模块在运行时可以加载到任意位置

正常的方法：为该引用生成一条重定位记录，然后动态链接器在程序加载的时候再解析它（需要链接器修改调用模块的代码段）

PIC方法：延迟绑定(lazy binding).i.e 将过程地址的绑定推迟到第一次调用该过程时

把函数地址的解析推迟到它实际被调用的地方，能避免动态链接器在加载时进行成百上千个其实并不需要的重定位

第一次调用过程的运行时开销很大，但是其后的每次调用都只会花费一条指令和一个间接的内存引用

通过GOT 和过程链接表（Procedure Linkage Table, PLT)的交互实现

GOT 是数据段的一部分，而PLT 是代码段的一部分

#### PLT

PLT 是一个数组，其中每个条目是 16 字节代码

PLT[0]是一个特殊条目，它跳转到动态链接器中

每个被可执行程序调用的库函数都有它自己的 PLT 条目。每个条目都负责调用一个具体的函数

PLT[1]调用系统启动函数(__libc_start_main), 它初始化执行环境，调用 main 函数并处理其返回值

#### GOT

和 PLT 联合使用时，GOT[0]和 GOT[1]包含动态链接器在解析函数地址时会使用的信息

G0T[2]是动态链接器在 **Id-linux.so** 模块中的入口点，即__ld_runtime_resolve，利用plt压入的栈查找对应的函数地址写回GOT中

其余的每个条目对应于一个被调用的函数，其地址需要在运行时被解析

每个条目都有一个相匹配的 PLT 条目

每个 GOT 条目初始时都指向它对应的 PLT 条目的第二条指令

```mermaid
sequenceDiagram
    程序调用函数->>GOT条目: ① 首次调用跳转到对应的PLT条目
    PLT->>动态链接器: ② 触发符号解析
    动态链接器->>共享库: ③ 查询函数真实地址
    共享库-->>动态链接器: 返回地址
    动态链接器->>GOT: ④ 将地址写入GOT条目
    GOT->>函数: ⑤ 后续调用直接跳转
```



第一条 PLT 指令通过对应的GOT进行间接跳转，间接跳转只是简单地把控制传送回PLT中的下一条指令

eg

![image-20250711001825083](csapp_charpter7.assets/image-20250711001825083.png)

相当于生成一小段代码，如调用printf

```asm
.text
#...
#调用printf的call指令
call printf_stub
#...
printf_sub:
	mov [printf重定位后的地址],%rax
	jmp %rax
.data
#...
#printf的存储（存储重定位后的地址）
```

i.e.动态链接每个函数需要用于存放外部函数地址的代码块（GOT），用于获取数据段记录的外部函数地址的代码（PLT）

延迟绑定的原理可以立即为，一开始GOT指向的是用于寻找对应函数地址的函数，该函数会更新GOT



## 库打桩机制

允许截获对共享库函数的调用，取而代之执行自己的代码

使用打桩机制，可以追踪对某个特殊库函数的调用次数，验证和追踪它的输人和输出值，或者甚至把它替换成一个完全不同的实现

给定一个需要打桩的目标函数，创建一个包装函数，它的原型与目标函数完全一样

使用某种特殊的打桩机制，可以欺骗系统调用包装函数而不是目标函数了

包装函数通常会执行它自己的逻辑，然后调用目标函数，再将目标函数的返回值传递给调用者

打桩可以发生在编译时、链接时或当程序被加载和执行的运行时

### 编译时打桩

e.g.

```c
//init.c
#include <stdio.h>
#include <malloc.h>

int main()
{
    int *p = malloc(32);
    free(p);
    return(0);
}
```

```c
//malloc.h
#define malloc(size) mymalloc(size)
#define free(ptr) myfree(ptr)

void *mymalloc(size_t size);
void myfree(void *ptr);
```

```c
// mymalloc.c
#ifdef COMPILETIME      // ← 条件编译开关
#include <stdio.h>

void *mymalloc(size_t size) {
    void *ptr = malloc(size);
    printf("malloc(%d)=%p\n", (int)size, ptr);
    return ptr;
}

void myfree(void *ptr) {
    free(ptr);
    printf("free(%p)\n", ptr);
}
#endif                 // ← 结束
```

```bash
linux> gcc -DCOMPILETIME -c mymalloc.c
linux> gcc -I. -o intc int.c mymalloc.o
```

`-DCOMPILETIME`定义宏 COMPILETIME（启用条件编译）

> 在**编译预处理阶段**激活条件编译代码块（`#ifdef COMPILETIME`）

`-I` 让预处理器优先搜索当前目录的头文件

**拦截用户程序**（`int.c`）：通过 `-I.`使 `#include <malloc.h>`**优先使用当前目录的桩头文件**（含重定向宏）

**保护包装函数**（`mymalloc.c`）：编译 `mymalloc.c`时**不**用 `-I.`→ 使其包含**系统标准头文件**（避免递归调用）

```mermaid
graph LR
    A[int.c] -->|"#include &lt;malloc.h&gt;"| B["预处理器操作"]
    B --> C{"-I. 生效？"}
    C -->|是| D[1. 优先搜索当前目录]
    D -->|"找到桩头文件 (malloc.h)"| E["宏替换 malloc → mymalloc"]
    C -->|否| F[直接搜索系统目录]
    
    G[mymalloc.c] -->|"不使用 -I. 参数"| H["使用系统标准头文件"]
    
    E --> I["编译后执行"]
    I --> J["输出追踪信息"]
    J --> K["malloc(32)=0x9ee010"]
    J --> L["free(0x9ee010)"]
    
    H --> M["包装函数使用真实 malloc"]
```

### 链接时打桩

```bash
# 编译阶段
linux> gcc -DLINKTIME -c mymalloc.c
linux> gcc -c int.c

# 链接阶段
linux> gcc -Wl,--wrap,malloc -Wl,--wrap,free -o intl int.o mymalloc.o
```

```c
#ifdef LINKTIME  // ← 条件编译起点
    /* 声明原始内存管理函数的符号 (由链接器解析) */
    void *__real_malloc(size_t size);  // 原始malloc的声明
    void __real_free(void *ptr);       // 原始free的声明
    
    /* 自定义malloc包装函数 */
    void *__wrap_malloc(size_t size) 
    {
        /* 1. 调用真实malloc函数 */
        void *ptr = __real_malloc(size);  
        
        /* 2. 注入调试逻辑 */
        printf("malloc(%d)=%p\n", (int)size, ptr);  // 记录内存分配
        
        /* 3. 返回分配的内存指针 */
        return ptr;
    }
    
    /* 自定义free包装函数 */
    void __wrap_free(void *ptr) 
    {
        /* 1. 调用真实free函数 */
        __real_free(ptr);  // 释放内存
        
        /* 2. 注入调试逻辑 */
        printf("free(%p)\n", ptr);  // 记录内存释放
    }
#endif           // ← 条件编译终点
```

- 原始函数被**自动重命名**为 `__real_malloc`和 `__real_free`
- -Wl,GCC的参数传递指令，意为："将后续内容传递给链接器(ld)"
- 格式要求：-Wl,<linker-option>
- ld 接收到 `--wrap malloc`和 `--wrap free`后激活重定向规则（--wrap选项的作用）
- **包装函数必须精确命名**：`__wrap_`+ 原函数名（大小写敏感）
- **原始函数调用符号固定**：`__real_`+ 原函数名（由链接器自动解析）
- --wrap,malloc逗号会被替换为空格 → 链接器接收 --wrap malloc

- `--wrap malloc`：将程序中的 `malloc`调用重定向到 `__wrap_malloc`
- `__real_malloc`：自动指向原始 `malloc`的符号（无需手动定义）

### 运行时打桩

编译时打桩需要能够访问程序的源代码

链接时打桩需要能够访问程序的可重定位对象文件

运行时打桩基于动态链接器的 **LD_PRELOAD** 环境变量

如果LD_PRELOAD环境变量被设置为一个共享库路径名的列表（以空格或分号分隔）

需要解析未定义的引用时，动态链接器（LD-LINUX.SO）会先搜索LD_PRELOAD库，然后才搜索任何其他的库

有了这个机制，当加载和执行任意可执行文件时，可以对任何共享库中的任何函数打桩，包括libc.so

```bash
# 编译共享库
linux> gcc -DRUNTIME -shared -fpic -o mymalloc.so mymalloc.c -ldl

# 编译主程序
linux> gcc -o intr int.c
```

- `-ldl`链接 **libdl 动态库**（Linux 动态加载接口库），提供对动态链接功能的底层访问支持

```c
#ifdef RUNTIME
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <dlfcn.h>

/* malloc 包装函数 */
void *malloc(size_t size)
{
    void *(*mallocp)(size_t size);
    char *error;
    
    mallocp = dlsym(RTLD_NEXT, "malloc"); /* 获取 libc 的 malloc 地址 */
    if ((error = dlerror()) != NULL) {
        fputs(error, stderr);
        exit(1);
    }
    char *ptr = mallocp(size); /* 调用 libc 的 malloc */
    printf("malloc(%d) = %p\n", (int)size, ptr);
    return ptr;
}

/* free 包装函数 */
void free(void *ptr)
{
    void (*freep)(void *) = NULL;
    char *error;
    
    if (!ptr)
        return;
    
    freep = dlsym(RTLD_NEXT, "free"); /* 获取 libc 的 free 地址 */
    if ((error = dlerror()) != NULL) {
        fputs(error, stderr);
        exit(1);
    }
    freep(ptr); /* 调用 libc 的 free */
    printf("free(%p)\n", ptr);
}
#endif
```

可以用 **LD** **PRELOAD** 对任何可执行程序的库函数调用打桩、

### **主流防打桩技术**

**静态链接（Static Linking）**

```bash
gcc -static -o my_program my_program.c  # 完全静态编译
```

代价：文件体积膨胀，失去动态库优势

**符号可见性控制（Symbol Visibility）**

```c
__attribute__((visibility("hidden"))) void sensitive_func() { 
    // 仅当前共享库内可见
}
```

- **作用**：限制符号导出范围
- **效果**：隐藏关键函数 → 无法被外部劫持

**函数指针混淆（Function Pointer Obfuscation）**

```c
// 运行时动态解析函数地址
void (*real_func)() = NULL;
void init() {
    real_func = dlsym(RTLD_DEFAULT, "func");
}
```

- **效果**：绕过`LD_PRELOAD`的静态劫持

**动态校验（Runtime Validation）**

```c
#include <dlfcn.h>
void validate_libc() {
    Dl_info dl_info;
    dladdr(&printf, &dl_info); // 检查printf是否来自合法路径
    if(strstr(dl_info.dli_fname, "/lib/x86_64-linux-gnu/libc.so.6") == NULL) 
        abort(); // 路径异常则崩溃
}
```

**加密指针（Encrypted Pointers）**

**效果**：运行时解密使用 → 劫持者无法获取真实地址

## 处理目标文件的工具

|  工具名称   |      功能描述      |                           关键特性                           |
| :---------: | :----------------: | :----------------------------------------------------------: |
|   **AR**    |   静态库操作工具   |          创建静态库，支持插入、删除、列出和提取成员          |
| **STRINGS** | 目标文件字符串提取 |             列出一个目标文件中所有可打印的字符串             |
|  **STRIP**  |  目标文件精简工具  |          从目标文件中删除符号表信息（减小文件大小）          |
|   **NM**    |   符号表查看工具   |             列出一个目标文件的符号表中定义的符号             |
|  **SIZE**   |   节信息分析工具   |            列出目标文件中节(section)的名字和大小             |
| **READELF** |  ELF文件分析工具   | 显示目标文件完整结构（含ELF头信息），**包含SIZE和NM的功能**  |
| **OBJDUMP** | 二进制分析终极工具 | 显示目标文件所有信息，最大作用是**反汇编.text节中的二进制指令** |