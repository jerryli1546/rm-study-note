# C 语言基础学习笔记

> 整理自 `C语言基础.c`。原文件的全部内容都以注释形式记录（相当于"代码即笔记"），这里整理为 Markdown，代码块已去注释还原并可编译运行。

## 目录

- [0. 第一个 C 程序](#0-第一个-c-程序)
- [1. C 语言的执行流程](#1-c-语言的执行流程)
- [2. 注释与快捷键](#2-注释与快捷键)
- [3. 关键字](#3-关键字)
- [4. 常量](#4-常量)
- [5. 变量](#5-变量)
- [6. 运算符](#6-运算符)
- [7. 流程控制](#7-流程控制)
- [8. 数组](#8-数组)
- [9. 函数](#9-函数)
- [10. 编程练习（OJ 题）](#10-编程练习oj-题)
- [11. 数组算法](#11-数组算法)
- [12. 其他练习](#12-其他练习)
- [13. 指针](#13-指针)
- [附：整理说明](#附整理说明)

---

## 0. 第一个 C 程序

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");   /* 输出 Hello, World! */
    return 0;                    /* 返回值为 0 表示程序正常结束 */
}
```

---

## 1. C 语言的执行流程

1. **编写代码**：`.c` 文件
2. **编译**：生成目标文件 `.obj`
3. **链接**：生成可执行文件 `.exe`
4. **执行**：运行可执行文件

---

## 2. 注释与快捷键

注释用于解释代码，不会被编译执行。

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl + /` | 单行注释 |
| `Ctrl + Shift + /` | 多行注释 |
| `Ctrl + Shift + \` | 取消多行注释 |

---

## 3. 关键字

关键字是具有特殊含义的标识符，C 语言共有 **32 个**关键字，不能用作变量名、函数名等。

---

## 4. 常量

常量是程序运行过程中值不能改变的量。

| 类型 | 说明 |
| --- | --- |
| 整型常量 | 整数类型的常量 |
| 浮点型常量 | 小数类型的常量 |
| 字符型常量 | 单个字符，由单引号括起，只能写一个字符 |
| 字符串常量 | 由一对双引号括起来的字符序列，通常直接输出 |

**输出格式控制符（占位符）：**

| 占位符 | 对应类型 |
| --- | --- |
| `%d` | 整型 |
| `%f` | 浮点型 |
| `%c` | 字符型 |
| `%s` | 字符串型 |

**练习：**

```c
#include <stdio.h>

int main()
{
    printf("%s,我的学校是湖南工学院, I am %d years old, my weight is %f kg, my gender is %s\n",
           "Li Zihan", 20, 65.5, "male");
    return 0;
}
```

---

## 5. 变量

变量是程序运行过程中值可以改变的量。

| 类型 | 说明 |
| --- | --- |
| 整型变量 | 用于存储整数类型的变量 |
| 浮点型变量 | 用于存储小数类型的变量 |
| 字符型变量 | 用于存储单个字符类型的变量 |
| 字符串型变量 | 用于存储字符串类型的变量 |

### 变量命名规则

1. 由字母、数字、下划线组成，不能以数字开头
2. 不能使用关键字作为变量名
3. 变量名区分大小写
4. 变量名不能包含空格
5. 变量名不能使用特殊字符
6. 变量名不能使用中文
7. 变量名不能使用标点符号
8. 变量名不能使用保留字
9. 变量名不能使用系统函数名
10. 变量名不能使用系统宏名

---

## 6. 运算符

### 6.1 算术运算符

| 运算符 | 含义 |
| --- | --- |
| `+` | 加法 |
| `-` | 减法 |
| `*` | 乘法 |
| `/` | 除法 |
| `%` | 取余 |
| `++` | 自增 |
| `--` | 自减 |

**自增 / 自减的两种形式：**

- **前置**（`++a`）：先自增 / 自减，再参与其他运算
- **后置**（`a++`）：先参与其他运算，再自增 / 自减

**练习：**

```c
#include <stdio.h>

int main()
{
    int a = 10;
    int b = 20;
    int c = a++ + ++b;          // c = 10 + 21 = 31
    printf("a = %d, b = %d, c = %d\n", a, b, c);
    return 0;
}
```

### 6.2 关系运算符

用于比较两个值的大小关系，结果为真（1）或假（0）。

| 运算符 | 含义 |
| --- | --- |
| `==` | 等于 |
| `!=` | 不等于 |
| `>` | 大于 |
| `<` | 小于 |
| `>=` | 大于等于 |
| `<=` | 小于等于 |

**练习：**

```c
#include <stdio.h>

int main()
{
    int a = 10;
    int b = 20;
    printf("a == b: %d\n", a == b);   // 0
    printf("a != b: %d\n", a != b);   // 1
    printf("a > b: %d\n", a > b);     // 0
    printf("a < b: %d\n", a < b);     // 1
    printf("a >= b: %d\n", a >= b);   // 0
    printf("a <= b: %d\n", a <= b);   // 1
    return 0;
}
```

### 6.3 逻辑运算符

| 运算符 | 含义 |
| --- | --- |
| `&&` | 与 |
| `\|\|` | 或 |
| `!` | 非 |

**短路原则：**

- 与运算 `&&`：当第一个条件为假时，第二个条件不再计算，直接返回假
- 或运算 `||`：当第一个条件为真时，第二个条件不再计算，直接返回真

**练习：**

```c
#include <stdio.h>

int main()
{
    int a = 10;
    int b = 20;
    printf("a > 0 && b > 0: %d\n", a > 0 && b > 0);   // 1
    printf("a > 0 || b < 0: %d\n", a > 0 || b < 0);   // 1
    printf("!(a > 0): %d\n", !(a > 0));               // 0
    return 0;
}
```

### 6.4 赋值运算符

| 运算符 | 含义 |
| --- | --- |
| `=` | 赋值 |
| `+=` | 加法赋值 |
| `-=` | 减法赋值 |
| `*=` | 乘法赋值 |
| `/=` | 除法赋值 |
| `%=` | 取余赋值 |

### 6.5 三元运算符

用于简化条件语句，语法：`条件表达式 ? 表达式1 : 表达式2`

```c
#include <stdio.h>

int main()
{
    int a = 10;
    int b = 20;
    int max = (a > b) ? a : b;    // a > b 为真取 a，否则取 b
    printf("max = %d\n", max);
    return 0;
}
```

### 6.6 位运算符

用于对整数类型的二进制位进行操作。

| 运算符 | 含义 |
| --- | --- |
| `&` | 按位与 |
| `\|` | 按位或 |
| `^` | 按位异或 |
| `~` | 按位取反 |
| `<<` | 左移 |
| `>>` | 右移 |

### 6.7 运算符优先级（笔记所记部分）

1. 括号运算符：`()`
2. 逻辑非、按位取反：`!`、`~`
3. 自增、自减：`++`、`--`
4. 乘、除、取余：`*`、`/`、`%`
5. 加、减：`+`、`-`
6. 移位：`<<`、`>>`

> 完整优先级还会继续包含关系、相等、按位与 / 异或 / 或、逻辑与 / 或、三元、赋值、逗号等，笔记尚未补齐。

---

## 7. 流程控制

### 7.1 顺序结构

按顺序执行代码。

### 7.2 分支结构

**`if` 语句**：根据条件执行代码。

```c
if (条件表达式)
{
    代码块
}
```

```c
#include <stdio.h>

int main()
{
    int a = 10;
    if (a > 0)
    {
        printf("a is positive\n");
    }
    return 0;
}
```

**`switch` 语句**：根据表达式的值选择执行的代码。

```c
switch (表达式)
{
    case 常量1:
        代码块1
        break;
    case 常量2:
        代码块2
        break;
    ...
    default:
        代码块n
}
```

```c
#include <stdio.h>

int main()
{
    int a;
    scanf("%d", &a);
    switch (a)
    {
    case 1:
        printf("a is 1\n");
        break;
    case 2:
        printf("a is 2\n");
        break;
    case 3:
        printf("a is 3\n");
        break;
    default:
        printf("a is not 1, 2, or 3\n");
    }
    return 0;
}
```

### 7.3 `if` 与 `switch` 的区别

1. `if` 语句可以处理范围条件（无限个），而 `switch` 语句只能处理（有限个）**常量值**
2. `if` 语句可以处理浮点数、字符、字符串等类型，而 `switch` 语句只能处理整数类型

### 7.4 case 穿透

- `switch` 语句中，如果没有 `break`，程序会继续执行下一个 `case` 语句，直到遇到 `break` 或者 `switch` 语句结束。
- 利用这一特性，可以让多个 `case` 共用同一段代码（多条件判断的简化写法）。
- 反之，忘记写 `break` 也是常见 bug 来源。

### 7.5 循环结构

**`for` 循环**：用于已知循环次数的情况。

```c
for (初始化表达式; 条件表达式; 更新表达式)
{
    代码块
}
```

```c
#include <stdio.h>

int main()
{
    for (int i = 0; i < 10; i++)
    {
        printf("%d\n", i);
    }
    return 0;
}
```

**`while` 循环**：用于未知循环次数的情况。

```c
while (条件表达式)
{
    代码块
}
```

**`do while` 循环**：用于至少执行一次的情况。

```c
do
{
    代码块
} while (条件表达式);
```

### 7.6 跳转语句

| 语句 | 作用 |
| --- | --- |
| `break` | 跳出循环或 `switch` 语句 |
| `continue` | 跳过本次循环，继续下一次 |
| `goto` | 无条件跳转到指定的标签 |
| `return` | 结束函数的执行，并返回值给调用者 |
| `exit()` | 结束程序的执行，并返回值给操作系统 |
| `assert()` | 调试阶段检查程序的正确性，条件不成立则终止程序 |

```c
goto 标签;

标签:
代码块
```

```c
return 值;
exit(值);
assert(条件表达式);
```

> 使用 `exit()` 和 `assert()` 需要包含 `<stdlib.h>`、`<assert.h>`。

### 7.7 循环嵌套练习：判断质数

质数是指大于 1 的自然数，除了 1 和它本身外，不能被其他自然数整除的数。

```c
#include <stdio.h>

int main()
{
    int n;
    int a = 0;
    scanf("%d", &n);
    if (n == 1)
    {
        printf("Not Prime");
    }
    else
    {
        for (int i = 2; i < n; i++)
        {
            if (n % i == 0)
            {
                a++;
            }
        }

        if (a == 0)
        {
            printf("Prime");
        }
        else
        {
            printf("Not Prime");
        }
    }
    return 0;
}
```

---

## 8. 数组

### 8.1 一维数组

用于存储相同类型的元素的集合。

```c
数据类型 数组名[数组长度];
```

```c
#include <stdio.h>

int main()
{
    int arr[5] = {1, 2, 3, 4, 5};
    for (int i = 0; i < 5; i++)
    {
        printf("%d\n", arr[i]);
    }
    return 0;
}
```

### 8.2 元素访问

通过下标访问数组中的元素，**下标从 0 开始**。

```c
#include <stdio.h>

int main()
{
    int arr[5] = {1, 2, 3, 4, 5};
    printf("arr[0] = %d\n", arr[0]);
    printf("arr[1] = %d\n", arr[1]);
    printf("arr[2] = %d\n", arr[2]);
    printf("arr[3] = %d\n", arr[3]);
    printf("arr[4] = %d\n", arr[4]);
    return 0;
}
```

### 8.3 数组的遍历

```c
#include <stdio.h>

int main()
{
    int arr[5] = {1, 2, 3, 4, 5};
    for (int i = 0; i < 5; i++)
    {
        printf("%d\n", arr[i]);   // for 循环打印出数组的每个元素
    }
    return 0;
}
```

### 8.4 内存中的数组

1. 数组在内存中是连续存储的，每个元素占用相同大小的内存空间
2. 数组名表示数组的首地址，即第一个元素的地址
3. 数组的下标表示元素在数组中的位置，从 0 开始
4. 数组的长度表示数组中元素的个数
5. 数组的类型表示数组中元素的类型
6. 数组的初始化表示数组中元素的初始值
7. 数组的访问表示通过下标访问数组中的元素

### 8.5 内存地址

- 内存地址是计算机中每个存储单元的唯一标识符
- 内存地址是一个整数，表示存储单元在内存中的位置
- 在 C 中，内存地址通过**指针**来表示和操作

### 8.6 数组中的内存地址

1. 数组中的每个元素都有一个唯一的内存地址
2. 数组名表示数组的首地址，即第一个元素的地址
3. 相邻元素的地址差 = 一个元素所占字节数

**练习：打印数组各元素的地址（`%p`）**

```c
#include <stdio.h>

int main()
{
    int arr[5] = {1, 2, 3, 4, 5};
    printf("arr = %p\n", arr);          // 数组名表示数组的首地址
    printf("&arr[0] = %p\n", &arr[0]);  // 第一个元素的地址
    printf("&arr[1] = %p\n", &arr[1]);  // 第二个元素的地址
    printf("&arr[2] = %p\n", &arr[2]);  // 第三个元素的地址
    printf("&arr[3] = %p\n", &arr[3]);  // 第四个元素的地址
    printf("&arr[4] = %p\n", &arr[4]);  // 第五个元素的地址
    return 0;
}
```

---

## 9. 函数

1. 写函数时，函数名后面要跟参数列表，参数列表中可以有多个参数，参数之间用逗号分隔
2. 函数调用时，函数名后面要跟参数列表，参数列表中可以有多个参数，参数之间用逗号分隔
3. `void` 函数没有返回值
4. 函数中返回值可以是常量，也可以是变量，也可以是表达式
5. 函数定义类型可以是 `int`、`float`、`double`、`char`、`void`，返回值的类型必须与函数声明类型一致

**示例：**

```c
int add(int a, int b)          // 声明 + 定义
{
    return a + b;
}

void printHello(void)          // 无返回值
{
    printf("Hello\n");
}
```

---

## 10. 编程练习（OJ 题）

### 10.1 魔法能量

> 在《迪迪卫》中，一次魔法的能量和五个参数有关：能量类型 `type`；发起者的攻击力 `A`，魔法强度 `B`；承受者的物理抗性 `C`，魔法抗性 `D`。
>
> - 如果 `type = 0`，能量数值为 `A + B`
> - 如果 `type = 1`，能量数值为 `max(A−C, 0) + max(B−D, 0)`
>
> 输入一行五个空格隔开的整数 `type, A, B, C, D`，输出一行一个整数，表示能量的数值。

```c
#include <stdio.h>

void max(int a, int b, int *result)
{
    if (a > b)
    {
        *result = a;
    }
    else
    {
        *result = b;
    }
}

int main()
{
    int type, A, B, C, D;
    scanf("%d %d %d %d %d", &type, &A, &B, &C, &D);
    if (type == 0)
    {
        printf("%d\n", A + B);
    }
    else if (type == 1)
    {
        int a, b;
        max(A - C, 0, &a);
        max(B - D, 0, &b);
        printf("%d\n", a + b);
    }
    return 0;
}
```

### 10.2 商店折扣（保留两位小数）

> 两种方案：① 购物满 `x` 元减 `y` 元（只能用一次）；② 直接打 `n` 折，即价格变为原先的 `n ÷ 10`。
> 四行，四个正整数 `x, y, n, p`，输出一行一个小数，表示最少需要支付的钱，保留两位小数。

```c
#include <stdio.h>

int main()
{
    int x, y, n, p;
    scanf("%d %d %d %d", &x, &y, &n, &p);

    double way1 = p >= x ? p - y : p;      // 满减方案
    double way2 = p * n / 10.0;            // 打折方案

    printf("%.2f\n", way1 < way2 ? way1 : way2);
    return 0;
}
```

### 10.3 汉字点阵压缩码

> 某汉字由 N×N 的 0 和 1 点阵组成。从第一行第一个符号开始，按书写顺序从左到右、由上至下，生成压缩码：第一个数表示连续几个 0，第二个数表示接下来连续几个 1，依次交替。
>
> 例如：
>
> ```text
> 0001000
> 0001000
> 0001111
> 0001000
> 0001000
> 0001000
> 1111111
> ```
>
> 对应压缩码：`7 3 1 6 1 6 4 3 1 6 1 6 1 3 7`（第一个数是 N，其余交替表示 0 和 1 的个数）。
>
> 输入一行若干整数（压缩码），输出 N×N 的 01 矩阵（不留空格）。

```c
#include <stdio.h>

int main()
{
    int n;
    if (scanf("%d", &n) != 1 || n <= 0)
    {
        return 1;
    }

    int total = n * n;
    int written = 0;
    int bit = 0;

    while (written < total)
    {
        int runLength;
        if (scanf("%d", &runLength) != 1 || runLength < 0)
        {
            return 1;
        }

        for (int i = 0; i < runLength && written < total; i++)
        {
            printf("%d", bit);
            written++;
            if (written % n == 0)          // 每 n 个换行
            {
                printf("\n");
            }
        }
        bit = 1 - bit;                     // 0/1 交替
    }

    return 0;
}
```

### 10.4 猪八戒偷笔记本

> 第一行：猪八戒开始偷笔记本的时间（`时:分:秒`）；第二行：孙悟空来偷平底锅的时间（`时:分:秒`）；第三行：猪八戒每秒能偷的笔记本数 `n`。保证第一个时间早于第二个时间。

```c
#include <stdio.h>

int main()
{
    int time1[3];
    if (scanf("%d:%d:%d", &time1[0], &time1[1], &time1[2]) != 3)
    {
        return 1;
    }

    int time2[3];
    if (scanf("%d:%d:%d", &time2[0], &time2[1], &time2[2]) != 3)
    {
        return 1;
    }

    if (time1[0] >= time2[0])
    {
        return 1;
    }

    int time1Seconds = time1[0] * 3600 + time1[1] * 60 + time1[2];
    int time2Seconds = time2[0] * 3600 + time2[1] * 60 + time2[2];

    if (time1Seconds >= time2Seconds)
    {
        return 1;
    }

    int num = time2Seconds - time1Seconds;
    printf("%d\n", num);                   // 注意：题目答案是 num * n（见文末说明）
    return 0;
}
```

---

## 11. 数组算法

### 11.1 查找算法

#### 顺序查找

从数组的第一个元素开始依次比较，直到找到目标元素或遍历完整个数组。

```c
#include <stdio.h>

int order(int arr[], int len, int num)
{
    for (int i = 0; i < len; i++)
    {
        if (arr[i] == num)
        {
            return i;                      // 找到返回下标
        }
    }
    return -1;                             // 未找到
}

int main()
{
    int arr[] = {11, 22, 33, 44, 55};
    int len = sizeof(arr) / sizeof(int);
    int num = 55;
    int result = order(arr, len, num);
    printf("%d\n", result);
    return 0;
}
```

#### 二分查找

在**有序**数组中，通过不断折半查找，直到找到目标元素或确定目标元素不存在。

```c
#include <stdio.h>

int binarySearch(int arr[], int size, int target)
{
    int left = 0;
    int right = size - 1;
    while (left <= right)
    {
        int mid = left + (right - left) / 2;   // 避免 (left + right) 溢出
        if (arr[mid] == target)
        {
            return mid;
        }
        else if (arr[mid] < target)
        {
            left = mid + 1;
        }
        else
        {
            right = mid - 1;
        }
    }
    return -1;
}

int main()
{
    int arr[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    int target;
    scanf("%d", &target);
    int index = binarySearch(arr, 10, target);
    if (index != -1)
    {
        printf("Found at index %d\n", index);
    }
    else
    {
        printf("Not found\n");
    }
    return 0;
}
```

### 11.2 排序算法

#### 冒泡排序

相邻元素两两比较，大的往后交换；每一轮把当前未排序部分的最大值"冒"到末尾。

```c
#include <stdio.h>

void bubbleSort(int arr[], int n)
{
    for (int i = 0; i < n - 1; i++)
    {
        for (int j = 0; j < n - i - 1; j++)
        {
            if (arr[j] > arr[j + 1])
            {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

int main()
{
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);
    bubbleSort(arr, n);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

#### 选择排序

每轮从未排序部分选出最小元素，与未排序部分的第一个元素交换。

```c
#include <stdio.h>

void selectionSort(int arr[], int n)
{
    for (int i = 0; i < n - 1; i++)
    {
        int minIndex = i;
        for (int j = i + 1; j < n; j++)
        {
            if (arr[j] < arr[minIndex])
            {
                minIndex = j;
            }
        }
        int temp = arr[i];
        arr[i] = arr[minIndex];
        arr[minIndex] = temp;
    }
}

int main()
{
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);
    selectionSort(arr, n);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

#### 插入排序

将数组分为已排序和未排序两部分，每次从未排序部分取出一个元素，插入到已排序部分的正确位置。

```c
#include <stdio.h>

void insertionSort(int arr[], int n)
{
    for (int i = 1; i < n; i++)
    {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key)
        {
            arr[j + 1] = arr[j];
            j = j - 1;
        }
        arr[j + 1] = key;
    }
}

int main()
{
    int arr[] = {12, 11, 13, 5, 6};
    int n = sizeof(arr) / sizeof(arr[0]);
    insertionSort(arr, n);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

#### 希尔排序

按增量 `gap` 把数组分成若干子序列，每个子序列做插入排序；逐渐缩小 `gap`，直到 `gap = 1` 时整个数组有序。

```c
#include <stdio.h>

void shellSort(int arr[], int n)
{
    for (int gap = n / 2; gap > 0; gap /= 2)
    {
        for (int i = gap; i < n; i++)
        {
            int temp = arr[i];
            int j;
            for (j = i; j >= gap && arr[j - gap] > temp; j -= gap)
            {
                arr[j] = arr[j - gap];
            }
            arr[j] = temp;
        }
    }
}

int main()
{
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);
    shellSort(arr, n);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

#### 归并排序

将数组不断二分，分别排序后再合并两个有序子数组。

```c
#include <stdio.h>

void merge(int arr[], int left, int mid, int right);

void mergeSort(int arr[], int left, int right)
{
    if (left < right)
    {
        int mid = left + (right - left) / 2;
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        merge(arr, left, mid, right);
    }
}

void merge(int arr[], int left, int mid, int right)
{
    int n1 = mid - left + 1;
    int n2 = right - mid;
    int L[n1], R[n2];

    for (int i = 0; i < n1; i++)
    {
        L[i] = arr[left + i];
    }
    for (int j = 0; j < n2; j++)
    {
        R[j] = arr[mid + 1 + j];
    }

    int i = 0, j = 0, k = left;
    while (i < n1 && j < n2)
    {
        if (L[i] <= R[j])
        {
            arr[k] = L[i];
            i++;
        }
        else
        {
            arr[k] = R[j];
            j++;
        }
        k++;
    }

    while (i < n1)
    {
        arr[k] = L[i];
        i++;
        k++;
    }

    while (j < n2)
    {
        arr[k] = R[j];
        j++;
        k++;
    }
}

int main()
{
    int arr[] = {12, 11, 13, 5, 6, 7};
    int n = sizeof(arr) / sizeof(arr[0]);
    mergeSort(arr, 0, n - 1);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

#### 快速排序

选一个基准值 `pivot`（这里取末尾元素），把数组划分成"小于等于基准"和"大于基准"两部分，再对两部分递归排序。

```c
#include <stdio.h>

int partition(int arr[], int low, int high);

void quickSort(int arr[], int low, int high)
{
    if (low < high)
    {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}

int partition(int arr[], int low, int high)
{
    int pivot = arr[high];
    int i = low - 1;

    for (int j = low; j < high; j++)
    {
        if (arr[j] <= pivot)
        {
            i++;
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
        }
    }

    int temp = arr[i + 1];
    arr[i + 1] = arr[high];
    arr[high] = temp;
    return i + 1;
}

int main()
{
    int arr[] = {10, 7, 8, 9, 1, 5};
    int n = sizeof(arr) / sizeof(arr[0]);
    quickSort(arr, 0, n - 1);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

#### 堆排序

把数组构建为最大堆，再反复取出堆顶（最大值）放到数组末尾，并重新调整堆。

```c
#include <stdio.h>

void heapify(int arr[], int n, int i)
{
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;

    if (left < n && arr[left] > arr[largest])
    {
        largest = left;
    }
    if (right < n && arr[right] > arr[largest])
    {
        largest = right;
    }
    if (largest != i)
    {
        int temp = arr[i];
        arr[i] = arr[largest];
        arr[largest] = temp;
        heapify(arr, n, largest);
    }
}

void heapSort(int arr[], int n)
{
    for (int i = n / 2 - 1; i >= 0; i--)   // 建堆
    {
        heapify(arr, n, i);
    }
    for (int i = n - 1; i > 0; i--)        // 逐个取出堆顶
    {
        int temp = arr[0];
        arr[0] = arr[i];
        arr[i] = temp;
        heapify(arr, i, 0);
    }
}

int main()
{
    int arr[] = {12, 11, 13, 5, 6, 7};
    int n = sizeof(arr) / sizeof(arr[0]);
    heapSort(arr, n);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

#### 桶排序（原文实现，实为计数排序）

```c
#include <stdio.h>
#include <stdlib.h>

void bucketSort(int arr[], int n)
{
    int max = arr[0];
    for (int i = 1; i < n; i++)
    {
        if (arr[i] > max)
        {
            max = arr[i];
        }
    }

    int *bucket = (int *)malloc((max + 1) * sizeof(int));
    for (int i = 0; i <= max; i++)
    {
        bucket[i] = 0;
    }
    for (int i = 0; i < n; i++)
    {
        bucket[arr[i]]++;
    }

    int index = 0;
    for (int i = 0; i <= max; i++)
    {
        while (bucket[i] > 0)
        {
            arr[index] = i;
            index++;
            bucket[i]--;
        }
    }

    free(bucket);
}

int main()
{
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);
    bucketSort(arr, n);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

#### 计数排序

统计每个值出现的次数，再按值从小到大回填（适用于数值范围不大的非负整数）。

```c
#include <stdio.h>
#include <stdlib.h>

void countingSort(int arr[], int n)
{
    int max = arr[0];
    for (int i = 1; i < n; i++)
    {
        if (arr[i] > max)
        {
            max = arr[i];
        }
    }

    int *bucket = (int *)malloc((max + 1) * sizeof(int));
    for (int i = 0; i <= max; i++)
    {
        bucket[i] = 0;
    }
    for (int i = 0; i < n; i++)
    {
        bucket[arr[i]]++;
    }

    int index = 0;
    for (int i = 0; i <= max; i++)
    {
        while (bucket[i] > 0)
        {
            arr[index] = i;
            index++;
            bucket[i]--;
        }
    }

    free(bucket);
}

int main()
{
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);
    countingSort(arr, n);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

---

## 12. 其他练习

### 12.1 成绩分类统计

输入 N 个成绩，分别统计 ≥ 85、≥ 60 且 < 85、< 60 的人数。

```c
#include <stdio.h>

int main()
{
    int N;
    scanf("%d", &N);

    int arr[101];
    for (int i = 0; i < N; i++)
    {
        scanf("%d", &arr[i]);
    }

    int a = 0;      // ≥ 85
    int b = 0;      // 60 ~ 84
    int c = 0;      // < 60

    for (int i = 0; i < N; i++)
    {
        if (arr[i] >= 85)
        {
            a++;
        }
        else if (arr[i] >= 60)
        {
            b++;
        }
        else
        {
            c++;
        }
    }

    printf("%d %d %d", a, b, c);
    return 0;
}
```

### 12.2 二进制转十进制

```c
#include <stdio.h>
#include <string.h>

int main() {
    char binary[64];
    int decimal = 0;
    int len, i;

    printf("请输入二进制数：");
    scanf("%s", binary);

    len = strlen(binary);

    for (i = 0; i < len; i++) {
        if (binary[i] == '1') {
            decimal += 1 << (len - 1 - i);
        } else if (binary[i] != '0') {
            printf("输入错误！请输入只有 0 和 1 的二进制数。\n");
            return 1;
        }
    }

    printf("十进制结果：%d\n", decimal);
    return 0;
}
```

### 12.3 十进制转二进制

思路：不断对 2 取余得到低位，把余数存入字符数组，最后逆序输出。

```c
#include <stdio.h>

void ten_change_two(int n)
{
    if (n == 0)
    {
        printf("0\n");
        return;
    }

    char arr[32];        // int 最多 32 位
    int i = 0;

    while (n > 0)
    {
        arr[i] = (n % 2) + '0';   // 余数转为字符
        n /= 2;
        i++;
    }

    for (int j = i - 1; j >= 0; j--)   // 逆序输出
    {
        putchar(arr[j]);
    }
    printf("\n");
}

int main()
{
    int num;
    scanf("%d", &num);
    ten_change_two(num);
    return 0;
}
```

### 12.4 数组逆序（双指针交换）

```c
#include <stdio.h>

void reverse_array(int arr[], int n)
{
    int left = 0;
    int right = n - 1;
    while (left < right)
    {
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        left++;
        right--;
    }
}

int main()
{
    int arr[] = {1, 2, 3, 4, 5};
    int n = sizeof(arr) / sizeof(arr[0]);
    reverse_array(arr, n);
    for (int i = 0; i < n; i++)
    {
        printf("%d ", arr[i]);
    }
    return 0;
}
```

---

## 13. 指针

### 13.1 指针类型

1. 指针是一个变量，它的值是另一个变量的地址
2. 指针类型是指针所指向的变量的类型
3. 指针类型可以是基本类型，也可以是结构体类型、数组类型、函数类型
4. 指针可以指向指针（多级指针，如 `int **p`）

### 13.2 指针的作用

1. 指针可以用来访问变量的值
2. 指针可以用来访问数组的元素
3. 指针可以用来访问结构体的成员
4. 指针可以用来访问 / 修改函数的参数（传址调用）

### 13.3 指针的声明

```c
类型 *指针变量名;
```

```c
int a = 10;
int *p = &a;      // p 保存 a 的地址
printf("%d\n", *p);   // 通过 p 解引用访问 a 的值 → 10
```

指针变量名可以是任意合法的标识符。

### 13.4 指针运算

1. 指针可以进行加减运算
2. 指针可以进行比较运算
3. 指针可以进行自增自减运算

> 注意：指针运算的单位是指针所指向的类型的大小。例如 `int *p` 做 `p + 1`，地址实际前进 `sizeof(int)` 个字节。

---

## 附：整理说明

整理时做了以下归并和修正，便于复习：

| 位置 | 原文情况 | 整理方式 |
| --- | --- | --- |
| 11. 数组算法 | 插入、选择、希尔、归并、快速、堆、桶、计数排序都写在"1. 查找算法"下面，随后"2. 排序算法"又把它们重复列了一遍 | 已拆成 11.1 查找算法（顺序、二分）与 11.2 排序算法，每种算法只保留一次 |
| 6.7 运算符优先级 | 第 2 条写成"按位取反、按位取反" | 应为"逻辑非 `!`、按位取反 `~`"；该列表本身也不完整 |
| 7.4 case 穿透 | 列了 7 条内容高度重复（"优化 / 简化 / 灵活性 / 可读性"等） | 合并为 3 条实际要点 |
| 归并排序、快速排序 | `merge` / `partition` 在调用之后才定义，原样编译会报隐式声明错误 | 已在文件顶部补函数原型声明 |
| 桶排序 | 代码与计数排序完全相同（按值计数回填） | 保留原实现并加注说明；真正的桶排序应按区间分桶再对各桶排序 |
| 10.4 猪八戒偷笔记本 | 只输出秒差 `num`，没有乘每秒偷的台数 `n` | 代码按原文保留，答案应为 `num * n`，已加注释 |
| 各算法示例 | 部分缺少 `#include <stdlib.h>`（`malloc` / `free`） | 已补上 |
| 13. 指针 | 原文只写到"指针运算"就结束，内容不完整 | 按原有 4 个小节整理，未擅自扩写 |
| 变量命名规则 | 第 5–10 条（特殊字符、中文、标点、保留字、系统函数名、系统宏名）语义有重叠 | 保留原文条目，阅读时可按"不能含非法字符 / 不能与已有名字冲突"两类记忆 |
