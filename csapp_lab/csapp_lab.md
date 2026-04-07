[TOC]
# datalab

常规，不做记录

# bomblab

## 符号表
符号表是编译器和链接器的核心数据结构，用于存储程序中所有​​符号（Symbols）​​的元信息
示例：
``` c++
// example.c
int global_var = 42;

int main() {
    static int local_static;
    return 0;
}
```
编译后符号表（简化）：
```asm
Symbol Table:
  Value      Type    Bind     Ndx Name
  00000000   FUNC    GLOBAL   0   main
  00000004   OBJECT  GLOBAL   1   global_var
  00000008   OBJECT  LOCAL    1   local_static
```
符号表字段：
| 字段                | 说明                                                                 |
|---------------------|----------------------------------------------------------------------|
| **符号值（Value）**  | 符号的内存地址或偏移量（如函数的入口地址）                           |
| **符号类型（Type）** | `FUNC`（函数）、`OBJECT`（变量）、`SECTION`（节区）等               |
| **绑定属性（Bind）** | `GLOBAL`（全局可见）、`LOCAL`（局部）、`WEAK`（弱符号）             |
| **所在节区（Ndx）**  | `.text`（代码）、`.data`（初始化数据）、`UND`（未定义外部符号）等    |
| **符号名称（Name）** | 符号的原始命名（可能被编译器修饰，如C++的命名重整）                  |

| 类型       | 绑定属性 | 可见性               | 示例                          |
|------------|----------|----------------------|-------------------------------|
| 全局符号   | GLOBAL   | 跨文件可见           | `int global;`                |
| 局部符号   | LOCAL    | 仅当前文件可见       | `static int internal;`       |
| 弱符号     | WEAK     | 可被同名GLOBAL符号覆盖 | `__attribute__((weak))`      |

| 类型      | 说明           | 典型命名               |
|-----------|----------------|------------------------|
| FUNC      | 函数           | `main`, `_start`       |
| OBJECT    | 变量           | `global_var`           |
| SECTION   | 节区           | `.text`, `.data`       |
| FILE      | 源文件名       | `example.c`           |
| NOTYPE    | 未定义类型     | 常见于汇编代码         |

> 节区（Section）是二进制文件（如可执行文件、目标文件、动态库）中的逻辑分段，用于存储不同类型的数据或代码

节区的主要作用包括：

    ​代码和数据的分离​​：区分可执行指令（.text）、全局变量（.data）、常量（.rodata）等。
    ​​内存权限管理​​：标记哪些部分可读（R）、可写（W）、可执行（X）。
    ​​链接和加载​​：帮助链接器合并符号，指导操作系统加载程序到内存。
    ​​调试和分析​​：存储调试信息（.debug）、符号表（.symtab）等。

## 典型的C程序编译过程
```mermaid
graph LR
    A[main.c] -->|预处理| B[main.i]
    B -->|编译| C[main.s]
    C -->|汇编| D[main.o]
    D -->|链接| E[program]
```

- 预处理（.c → .i）
    处理 #include、#define 等指令
    命令：gcc -E main.c -o main.i

- 编译（.i → .s）
    生成平台相关的汇编代码
    命令：gcc -S main.i -o main.s

- 汇编（.s → .o）
    转换为机器码（二进制）
    命令：as main.s -o main.o 或 gcc -c main.s

- 链接（.o → 可执行文件）
    合并多个 .o 和库文件
    命令：gcc main.o -o program

```bash
objdump -d main.o      # 反汇编代码段
readelf -s main.o      # 查看符号表
file program          # 查看文件类型
ldd program           # 查看依赖的动态库
ar x libmath.a        # 解压出 math.o, calc.o 等
```
# attacklab
ctarget：易受代码注入攻击的可执行程序

rtarget：易受面向返回的编程攻击的可执行程序

cookie.txt：一个 8 位数的十六进制代码，将用作攻击中的唯一标识符。

farm.c：目标的“小工具场”的源代码，将使用它来生成面向返回的编程攻击

hex2raw：用于生成攻击字符串的实用程序


解决方案不得使用攻击来规避程序中的验证代码。具体而言，合并到攻击字符串中以供 ret 指令使用的任何地址都应指向以下目的地之一：

– The addresses for functions touch1, touch2, or touch3.

– The address of your injected code

– The address of one of your gadgets from the gadget farm

CTARGET 和 RTARGET 都从标准输入中读取字符串。他们使用下面定义的函数 getbuf 来执行：
```c
 unsigned getbuf()
 {
    char buf[BUFFER_SIZE];
    Gets(buf);
    return 1;
 }
```
函数 Gets 类似于标准库函数 gets，它从标准输入（以 '\n' 或文件结尾）中读取字符串，并将其（连同 null 终止符）存储在指定的目标

BUFFER_SIZE 是特定于程序版本的编译时常量

函数 Gets（） 和 gets（） 无法确定其目标缓冲区是否足够大以存储它们读取的字符串。它们只是复制字节序列，可能会超出在目的地分配的存储边界

如果用户键入并由 getbuf 读取的字符串足够短，则 getbuf 显然将返回 1

利用字符串不得包含任何中间位置的字节值 0x0a，因为这是换行符 （'\n'） 的 ASCII 码。当 Gets 遇到此字节时，它将假定你打算终止字符串

HEX2RAW 需要两位数的十六进制值，由一个或多个空格分隔。因此，如果要创建十六进制值为 0 的字节，则需要将其写入 00。要创建单词 0xdeadbeef 您应该将 “ef be ad de” 传递给 HEX2RAW （请注意 little-endian 字节排序所需的反转）

前三个涉及对 CTARGET 的代码注入（CI）攻击，而后两个涉及对 RTARGET 的面向返回编程（ROP）攻击
## 使用 HEX2RAW
HEX2RAW 将十六进制格式的字符串作为输入。在此格式中，每个字节值由两个十六进制数字表示。例如，字符串 “012345” 可以以十六进制格式输入为 “30 31 32 33 34 35 00”，字符串的结尾由 null 字节表示。

传递给 HEX2RAW 的十六进制字符应由空格（空格或换行符）分隔

HEX 2RAW 支持 C 样式的块注释，可以标记漏洞利用字符串的各个部分

在文件 exploit.txt 中生成十六进制格式的漏洞利用字符串，则可以通过多种不同的方式将原始字符串应用于CTARGET 或 RTARGET

可以自己编写s文件，然后生成.o文件，用objdump反汇编，得到对应的机械码，最后将机器码传递给HEX2RAW以到达代码注入的结果

```bash
unix> gcc -c example.s
unix> objdump -d example.o > example.d
```

## ctarget
该程序的设置方式使堆栈位置在一次运行到下一次运行中保持一致，因此堆栈上的数据可以被视为可执行代码。这些功能使程序容易受到攻击，其中利用字符串包含可执行代码的字节编码
### level1
漏洞利用字符串将重定向程序以执行现有过程
任务：让 CTARGET 在 getbuf 执行其 return 语句时执行 touch1 的代码，而不是返回 test

漏洞利用字符串也可能损坏堆栈中与此阶段没有直接关系的部分，但这不会导致问题，因为 touch1 会导致程序直接退出

tip：
定位 touch1 的起始地址的字节表示形式，以便 getbuf 代码末尾的 ret 指令将控制权转移给 touch1

注意字节排序

buf 在 getbuf 的堆栈帧中的位置取决于编译时常量 BUFFER_SIZE 的值，以及 GCC 使用的分配策略。您需要检查反汇编代码以确定其位置

#### 解决过程
获取汇编文件
```bash
objdump -d ctarget >ctarget.s
```

touch1的信息：`00000000004017c0 <touch1>:`

思考：
```asm
callq 0x401140 <func>  # 等价于：
   pushq %rip          ; 将下条指令地址（返回地址）压入栈#%rip 存储当前代码段（CS）中下一条待执行指令的地址
   jmpq <func>         ; 跳转到目标函数
```
等价于需要写入：
```asm
pushq 0x4017c0
```
或者
```asm
callq 0x4017c0
```
或者将0x4017c0注入%肉食品+0x28处
getbuf的形式：
```asm
00000000004017a8 <getbuf>:
  4017a8:	48 83 ec 28          	sub    $0x28,%rsp
  4017ac:	48 89 e7             	mov    %rsp,%rdi
  4017af:	e8 8c 02 00 00       	callq  401a40 <Gets>
  4017b4:	b8 01 00 00 00       	mov    $0x1,%eax
  4017b9:	48 83 c4 28          	add    $0x28,%rsp
  4017bd:	c3                   	retq   
  4017be:	90                   	nop
  4017bf:	90                   	nop
```
因此缓冲区大小为40个字节
调用getbuf的函数：
```asm
0000000000401968 <test>:
  401968:	48 83 ec 08          	sub    $0x8,%rsp
  40196c:	b8 00 00 00 00       	mov    $0x0,%eax
  401971:	e8 32 fe ff ff       	callq  4017a8 <getbuf>
  401976:	89 c2                	mov    %eax,%edx
  401978:	be 88 31 40 00       	mov    $0x403188,%esi
  40197d:	bf 01 00 00 00       	mov    $0x1,%edi
  401982:	b8 00 00 00 00       	mov    $0x0,%eax
  401987:	e8 64 f4 ff ff       	callq  400df0 <__printf_chk@plt>
  40198c:	48 83 c4 08          	add    $0x8,%rsp
  401990:	c3                   	retq   
```
尝试查看注入导致的影响,发现小tip
```bash
./ctarget -q
```
由于无法连接上服务器，所以需要加上-q指令

hexdump是一个​​命令行二进制文件查看和分析工具​​，用于以十六进制格式显示文件内容

请使用hex2raw转化，hexdump是查看用的

### level2
#### 解决过程
`touch2`的函数原型：`void touch2(unsigned val)`

函数的第一个参数是在寄存器 %rdi 中传递的

注入的代码应该将 register 设置为您的 cookie，然后使用 ret 指令将控制权转移到 touch2 中的第一条指令

cookie：0x59b997fa

请勿尝试在漏洞利用代码中使用 jmp 或 call 指令

这些指令的目标地址编码很难制定。对所有控制权转移使用 ret 指令，即使没有从呼叫中返回

可以和1一样，将一个地址注入到栈中，使之跳转到一条指令中

```asm
pushq 0x4017ec
move 0x59b997fa %rdi
ret
```
经检验，无使用栈地址随机化技术，跑getbuf时%rsp地址固定，为0x5561dc78
```bash
(gdb) x $rsp
0x5561dc78:     0x00000000
(gdb) x $rsp+0x28
0x5561dca0:     0x004017c0
(gdb) x $rsp+0x27
0x5561dc9f:     0x4017c000
```
因此将注入地址设置为0x5561dc78，在此处加入自己的代码
```asm
pushq 0x4017ec
movq $0x59b997fa,%rdi
ret
```
发现错误pushq后面的操作数忘了加$

### level3
`touch3`的函数原型：`void touch3(char *sval)`，位置为0x4018fa

同时需要满足`hexmatch(cookie, sval)!=0`i.e.cookie对应的字符串表示等于sval

hexmatch调用%rdi和%rsi作为参数传入

需要在漏洞利用字符串中包含 Cookie 的字符串表示形式。字符串应由 8 个十六进制数字（从最高有效到最低有效排序）组成，没有前导“0x”

在任何 Linux 计算机上键入 “man ascii” 以查看所需字符的字节表示形式

注入的代码应将 register %rdi 设置为此字符串的地址

当调用函数 hexmatch 和 strncmp 时，它们会将数据推送到堆栈上，从而覆盖保存 getbuf 使用的缓冲区的内存部分。因此，需要小心放置 cookie 的字符串表示形式的位置

可以考虑将cookie对应的字符串存在%rsp上方的位置，即test调用的位置，或者说$rsp+0x28以上

cookie:59b997fa->35 39 62 39 39 37 66 61 00
> 00用于结束

字符串是字节序列，不受CPU大小端影响（与整型不同），同时需要连续存放

发现无法改动$rsp+29及以上的内容

使用0x5561dc78用于存储,即栈顶

## rtarget
使用随机化，以便堆栈位置在每次运行中都不同。这使得无法确定注入的代码将位于何处

将保存堆栈的内存部分标记为不可执行，因此即使可以将 program counter 设置为注入代码的开头，程序也会失败并出现分段错误

通过执行现有代码而不是注入新代码，在程序中完成有用的作。最一般的形式称为面向返回的编程 （ROP）

ROP 的策略是识别现有程序中的字节序列，这些字节序列由一个或多个指令组成，后跟指令 ret。此类段称为小工具

### level2
对于第 4 阶段，重复第 2 阶段的攻击，但使用小工具农场中的小工具对程序 RTARGET 进行重复

可以使用小工具构建解决方案，并且仅使用前 8 个 x86-64 寄存器 （%rax–%rdi）

需要的所有小工具都可以在 rtarget 代码区域找到，该区域由函数 start_farm 和 mid_farm 分隔

当 Gadget 使用 popq 指令时，它将从堆栈中弹出数据

漏洞利用字符串将包含 Gadget 地址和数据的组合
![IMAGH1](csapp_lab.assets/IMAGE1.png)

图说明了如何设置堆栈以执行 n 个 gadget 序列

在此图中，堆栈包含一系列 Gadget 地址

每个 Gadget 都由一系列指令字节组成，最后一个是 0xc3，用于编码 ret 指令

当程序执行从此配置开始的 ret 指令时，它将启动一系列 gadget 执行，每个 gadget 末尾的 ret 指令会导致程序跳转到下一个 gadget 的开头

#### 解决过程
任务：传递cookie到rdi，调用touch2

RTARGET和CTARGET的区别不大，使用随机化，以便堆栈位置在每次运行中都不同，将保存堆栈的内存部分标记为不可执行

反汇编RTARGET
```bash
~/csapplab/attacklab/target1$ objdump -d rtarget >rtarget.s
```

因此仅需要利用工具将cookie传入rdi，随后通过写入地址的形式调用touch2即可

除了农场里面的函数，我还可以使用各种pop和mov函数，可以看表

因此，我可以将cookie写在栈中（rsp+0x28以上），通过pop的方式写入寄存器

Gadget 场由 rtarget 副本中的 start_farm 和 end_farm 函数划分

不要尝试从程序代码的其他部分构造 Gadget

因此我们需要做的实际为用fram中的函数构造pop和mov

fram里的pop有58 5c，对应%rax和%rsp

因此考虑用movq %rax %rdi，或者movq %rsp %rdi传递cookie

对应48 89 c7，和48 89 e7

前者在addval_273、setval_237、setval_426、出现，找不到后者

addval_273后面紧跟c3，使用这个

58有两种，后面跟90和92，对应nop 和xchg %edx, %eax

后者会改变eax的值，使用addval_219的58

### level3
对 RTARGET 执行 ROP 攻击，以使用指向 Cookie 的字符串表示形式的指针调用函数 touch3

##### 解决过程

可以和phase3一样，将cookie存储在%rsp中

对应之前fram里的pop里有rsp，即5c

用rdi存储字符串的地址，需要使用与rdi相关的操作

因此，我们需要得到rsp的地址，并将其写入一个寄存器中，通过或者不通过move，直到它被写入rdi中

由于我们需要借助gadet，所以cookie应该存储在一个安全的地方，因为rsp实际会被释放，所以我们应该使用rsp+0x28之后的位置

通过偏移量来进行相关操作

同时，我们既然可以将rsp的地址放入rdi中，所以，我们可以通过fram中提供的各种lea指令，来实现对rsp地址的偏移

因此，目前的需要为：将rsp地址偏移后写入rdi，之后调用touch，使用rdi中的地址作为字符串地址

仅有两种movq，为c7与e0，对应rax到rdi，和rsp到rax

对应movl，较多，不进行统计

lea中得到的地址全放在eax，可以使用movl指令,有c2，c7，对应edx和edi

个人倾向于c7，setval_426中有不影响寄存器的c7

目前的问题为如何得到rsp的地址，以及如何将rsp的地址写入rax或者rdi

**犯傻了，rsp本就是栈顶的地址**

对rsp的地址偏移考虑使用add_xy中的lea    (%rdi,%rsi,1),%rax

原因：用各种addval个人感觉过于愚蠢

那现在我们需要得到一条将偏移量传入rsi的指令

pop可以实现将偏移量传入rax和rsp，我们肯定不需要去动rsp中的地址

考虑怎么将rax中的地址进行转移，地址为64位的，仅8个字节，使用movl即可完成

因此考虑一下rax可以通过什么进行转移

```mermaid
graph LR
rax --> |movq|rdi
eax --> |movl|edx
eax --> |movl|edi
edx --> |movl|ecx
ecx --> |movl|esi
rax -->eax
eax -->rax
```
因此，偏移量可以通过eax到edx到ecx到esi

eax到edx：getval_481

edx到ecx:发现对应指令后面跟着千奇百怪的指令，发现38 C9，08 DB可以在不影响的情况下解决相关问题，对应getval_159，getval_311

| 机器码      | 指令              | 长度   | 操作                              |
|-------------|-------------------|--------|----------------------------------|
| `48 C0`     | (不完整)          | 2字节  | 64位移位指令前缀                  |
| `38 C9`     | `cmp cl, cl`      | 2字节  | 比较 CL 与自身 (设置 ZF=1)       |
| `08 DB`     | `or bl, bl`       | 2字节  | BL 或 BL (结果不变，ZF=0)        |
| `91 C3`     | `xchg rcx, rax; ret` | 2字节 | 交换 RCX/RAX 并返回              |

ecx到esi：addval_436

> movl的目的操作为寄存器时，会把寄存器的高4字节设置为0

```
字符填充
pop rax
偏移量
eax到edx
edx到ecx
ecx到esi
rsp到rax
rax到rdi #偏移量为0处
lea    (%rdi,%rsi,1),%rax #rsi内需要为小端序，因为地址为小端序
rax到rdi
touch3
字符串
```

> 在ret时会自动pop

# arrchlab

模拟器模拟了三种不同的处理器设计：SEQ、SEQ+ 和 PIPE

yas：Y86-64 汇编器

yis：Y86-64 指令 (ISA) 模拟器

hcl2c：HCL 到 C 的转换器

hcl2v：HCL 到 Verilog 的转换器

ssim：SEQ 模拟器

ssim+：SEQ+ 模拟器

psim：PIPE 模拟器

由于数据和代码共享相同的地址空间，程序很容易覆盖某些代码，导致尝试执行被覆盖的指令时出现完全混乱。将堆栈设置得离代码足够远以避免这种情况非常重要

模拟器不允许任何大于 0x0FFF 的地址。此外，如果您修改跨越很大范围地址的内存位置，内存显示将变得难以处理

## partA

编写并模拟三个 Y86-64 程序。这些程序所需的行为由 `examples.c`中的示例 C 函数定义

可以先用 YAS 程序汇编它们，然后用指令集模拟器 YIS 运行它们，以此来测试你的程序

```assembly
.align 8        # 64位对齐（每个元素占16字节）
ele1:           # 第一个链表节点
.quad 0x00a     # 节点值：十六进制0x00a（十进制10）
.quad ele2      # 指向下一个节点的指针（ele2地址）

ele2:           # 第二个链表节点
.quad 0x0b0     # 节点值：十六进制0x0b0（十进制176）
.quad ele3      # 指向下一个节点的指针（ele3地址）

ele3:           # 第三个链表节点
.quad 0xc00     # 节点值：十六进制0xc00（十进制3072）
.quad 0         # 空指针（链表结束标志）
```

每个`.quad`声明在内存中分配一个固定大小的64位（8字节）空间，紧跟`.quad`后的数值会被写入分配的空间（例如`.quad 0x00a`将十六进制值`0x00a`存入内存）

> 去看看abs-asum-cmov相关的代码
