[TOC]

# 优化程序性能

选择合适的算法与数据结构

理解编译器的能力与局限性

探索并行化

## 优化编译器的能力和局限性

内存别名引用：两个指针可能指向同一个内存位置

编译器在无法确定两个指正是否指向同一个位置时，会假设所有可能情况均发生，来限制优化

使用全局变量可能的影响

![image-20250704145632240](csapp_charpter5.assets/image-20250704145632240.png)

编译器不会把func1优化为fun2

循环展开（后续讨论）：

<img src="csapp_charpter5.assets/image-20250704145902825.png" alt="image-20250704145902825" style="zoom: 33%;" />

<img src="csapp_charpter5.assets/image-20250704145905715.png" alt="image-20250704145905715" style="zoom: 33%;" />

CPE：每个元素执行所需要的周期数

## 优化示例

优化前的代码：

```c
#define IDENT 1  // 乘法单位元
#define OP *     // 乘法操作符

#define IDENT 0  // 加法单位元
#define OP +     // 加法操作符

typedef struct {
    long len;        // 向量长度
    data_t *data;    // 指向数据数组的指针
} vec_rec, *vec_ptr; // 结构体类型和指针类型

void combine1(vec_ptr v, data_t *dest) {
    long i;
    *dest = IDENT; // 初始化结果值
    
    for(i = 0; i < vec_length(v); i++) {
        data_t val;
        get_vec_element(v, i, &val); // 获取向量元素
        *dest = *dest OP val;        // 执行聚合操作
    }
}
```

优化1:代码移动

```C++
long length=vec_length(v);
```

> 编译器无法判断代码移动后会产生副作用

优化2：消除函数调用

```cpp
void combine3(vec_ptr v, data_t *dest) 
{
    long i;
    long length = vec_length(v);       // 1. 预存向量长度
    data_t *data = get_vec_start(v);   // 2. 直接获取数据指针
    
    *dest = IDENT;                     // 3. 初始化聚合结果
    
    for (i = 0; i < length; i++) {     // 4. 循环展开优化
        *dest = *dest OP data[i];      // 5. 直接内存访问
    }
}
```

> 此处性能并没有显著提升，反而有些下降

优化3：消除内存引用

```cpp
// 建议的进一步优化版本 (combine4)
void combine4(vec_ptr v, data_t *dest) {
    long i;
    long length = vec_length(v);
    data_t *data = get_vec_start(v);
    data_t acc = IDENT;  // 使用局部变量避免内存重复写入
    
    for(i = 0; i < length; i++) {
        acc = acc OP data[i]; 
    }
    *dest = acc;  // 最终结果一次性写入
}
```

> 源代码中每次循环对dest的操作涉及了两次读内存，一次写内存操作，优化后仅执行一次读操作，写操作发生在最后
>
> 局部变量通常会被编译器分配到 **寄存器**，比访问内存快得多

## 现代处理器（指令级并行）

包含ICU（指令控制单元），EU（执行单元）

![image-20250704153605695](csapp_charpter5.assets/image-20250704153605695.png)

读操作由加载单元执行，写操作由存储单元执行

将任务在一组专门的硬件单元里分割，，EU可以并行执行多个操作

乱序执行：允许指令的执行顺序与原始程序的顺序不一致

投机执行：现代处理器通过分支预测技术来预测分支是否执行，同时预测分支的目标地址，甚至在不确定分支预测是否正确前就开始执行，预测错误会设置为分支点之前的状态，执行另一个分支，该技术下执行结果不会存放在寄存器文件或者内存，直到确认

> Branch结果用于判断是否正确，而非预测往哪执行

退役单元：包含寄存器文件，控制寄存器更新，指令在译码时相关信息保存在一个先进先出的队列中，，当一条指令完成，且所有引起该指令的分支点预测正确，指令退役，寄存器更新进行，反之指令清空，丢弃结果

功能单元：

![image-20250704153823734](csapp_charpter5.assets/image-20250704153823734.png)

性能：

![image-20250704154316344](csapp_charpter5.assets/image-20250704154316344.png)

latency：延迟，完成运算所需要的总时间

issue：发射时间，两次运算之间间隔的最小时钟周期数

capacity：并行执行的数量

对于除法，其发射时间等于延迟，在开始一条新运算前，除法器必须完成整个除法

## 数据流图

![image-20250704155030880](csapp_charpter5.assets/image-20250704155030880.png)

> 延迟界限与吞吐量界限的CPE值.i.e完成**一个**操作所需的最少时钟周期数,CPU 在**单位时间内**能执行的最大操作数

- **延迟界限**：CPE ≥ 操作的延迟
- **吞吐量界限**：CPE ≥ 1 / 吞吐量

最终优化函数的两个界限

![image-20250704155456794](csapp_charpter5.assets/image-20250704155456794.png)

取出循环部分的汇编

```asm
; Inner loop of combine4. data_t = double, OP = *
; acc in %xmm0, data+i in %rdx, data+length in %rax
.L25:
    vmulsd (%rdx), %xmm0, %xmm0  ; Multiply acc by data[i]
    addq   $8, %rdx              ; Increment data+i
    cmpq   %rax, %rdx            ; Compare to data+length
    jne    .L25                  ; If !=, goto loop
```

对于的数据流图：

![image-20250704160122121](csapp_charpter5.assets/image-20250704160122121.png)

寄存器分类：

|    类型    | 数据流向  |   生命周期   |
| :--------: | :-------: | :----------: |
| Read-only  | CPU→指令  |     永久     |
| Write-only | 指令→硬件 |     瞬时     |
|   Local    |  可读写   | 函数调用期间 |
|    Loop    |  可读写   |   循环体内   |

以上面的循环为例，%rax为只读寄存器，条件码寄存器为局部寄存器，%rdx，%xmm0为循环寄存器

> 循环寄存器之间的操作链成为了限制程序性能的关键因素

![image-20250704160809223](csapp_charpter5.assets/image-20250704160809223.png)

左侧仅保留数据相关，右侧仅保留影响程序数据流的操作

据此得到完整数据流

<img src="csapp_charpter5.assets/image-20250704160958698.png" alt="image-20250704160958698" style="zoom:50%;" />

此时可以根据延迟时间找出关键路径（图中为红色）

## 循环展开

减少与程序结果无关操作的数量，减少计算中关键路径的操作数量

循环条件减半时，循环索引以及条件分支的操作均减少

![image-20250704162302183](csapp_charpter5.assets/image-20250704162302183.png)

性能分析：

![image-20250704162321157](csapp_charpter5.assets/image-20250704162321157.png)

> 其他的受延迟时间所限

## 提高并行性

![image-20250704162531746](csapp_charpter5.assets/image-20250704162531746.png)

> 此处也可以称为2x2循环展开

> 第二个循环用于处理总长非偶数的情况

性能分析：

![image-20250704162657567](csapp_charpter5.assets/image-20250704162657567.png)

> 可以继续进行并行，直到到达吞吐量界限

## 括号改变

![image-20250704163157183](csapp_charpter5.assets/image-20250704163157183.png)

![image-20250704163212111](csapp_charpter5.assets/image-20250704163212111.png)

优化的数据流图

![image-20250704163343357](csapp_charpter5.assets/image-20250704163343357.png)

仅一个乘法操作形成了循环寄存器之间的数据相关链

## 理解内存性能

当并行过多时，性能不升反而下降

![image-20250704170254454](csapp_charpter5.assets/image-20250704170254454.png)

当并行过多时，局部变量会保存在栈（在内存里）上，多了读写开销

原因：现代寄存器中的保存浮点数的寄存器仅16个

### 加载延时

##

```c
typedef struct ELF {
    struct ELE *next;  // 指向下一个节点的指针
    long data;        // 节点数据域
} list_ele, *list_ptr; // 类型别名：list_ele(结构体), list_ptr(指针)
/**
 * @brief 计算链表长度
 * @param ls 链表头节点指针
 * @return 链表节点总数
 */
long list_len(list_ptr ls) {
    long len = 0;          // 长度计数器初始化
    
    while (ls) {           // 遍历条件：当前节点非NULL
        len++;             // 计数器递增
        ls = ls->next;     // 移动到下一个节点
    }
    return len;            // 返回最终长度
}
```

该函数CPE=4.0

| 寄存器 | 变量名 | 作用描述         |
| ------ | ------ | ---------------- |
| `%rax` | `len`  | 链表长度计数器   |
| `%rdi` | `ls`   | 当前链表节点指针 |

```asm
; 功能：计算链表长度（直到遇到NULL指针）
.L3:
    addq    $1, %rax       ; 计数器+1 (黄色指令)
    movq    (%rdi), %rdi   ; 取next指针 (绿色指令)
    testq   %rdi, %rdi     ; 检测是否为NULL (绿色指令)
    jne     .L3            ; 非NULL则循环 (红色指令)
```

关键路径   ` movq (%rdi), %rdi`

### 存储性能

不影响寄存器的值，一般不会产生数据相关，数据相关一般是由于加载操作导致的，即写/读相关

