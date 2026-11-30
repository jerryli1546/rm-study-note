# C++ 基础学习笔记

> 整理自 `C++基础.cpp`。原文件中的知识点几乎都以注释形式记录，这里恢复为可读的 Markdown 结构，代码块已去注释还原。

## 目录

- [0. 第一个程序：Hello World](#0-第一个程序hello-world)
- [1. 常量](#1-常量)
- [2. 变量](#2-变量)
- [3. 标识符与关键字](#3-标识符与关键字)
- [4. 数据类型](#4-数据类型)
- [5. 数据输入 cin](#5-数据输入-cin)
- [6. 小练习：猜数字](#6-小练习猜数字)
- [7. 手动编译的步骤](#7-手动编译的步骤)
- [8. 面向对象编程（OOP）](#8-面向对象编程oop)
- [9. 命名空间](#9-命名空间)
- [10. 综合示例：Box 体积计算](#10-综合示例box-体积计算)
- [11. 文件操作](#11-文件操作)
- [附：整理说明](#附整理说明)

---

## 0. 第一个程序：Hello World

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello, World!" << endl;
    return 0;
}
```

---

## 1. 常量

### 1.1 `const` 常量

```cpp
const int a = 10;          // 定义一个整型常量 a，值为 10
cout << "a = " << a << endl;
```

### 1.2 `constexpr` 常量

```cpp
constexpr int b = 20;      // 定义一个整型常量 b，值为 20
cout << "b = " << b << endl;
```

### 1.3 `const` 和 `constexpr` 的区别

| 关键字 | 特点 |
| --- | --- |
| `const` | 运行期只读，初始化后值**不可修改**；可以在运行时才确定值 |
| `constexpr` | 必须在**编译期**就确定其值，常用于数组长度、模板参数等场景 |

### 1.4 符号常量

用 `#define` 定义（宏），**不需要分号结尾**：

```cpp
#define PI 3.14159
#define MAX_SIZE 100      // 不需要分号结束

cout << "MAX_SIZE = " << MAX_SIZE << endl;
```

---

## 2. 变量

### 2.1 定义变量

```cpp
int c = 30;                // 定义一个整型变量 c，值为 30
cout << "c = " << c << endl;
```

### 2.2 变量的作用域

用花括号 `{}` 划定的块作用域，出了块变量就失效：

```cpp
{
    int d = 40;            // 定义一个整型变量 d，值为 40
    cout << "d = " << d << endl;
}
```

---

## 3. 标识符与关键字

### 3.1 标识符

标识符是程序中用来标识变量、函数、类等的名称。标识符必须以字母或下划线开头，后面可以跟字母、数字或下划线。

### 3.2 关键字

关键字是 C++ 语言中预定义的保留字，具有特定含义，不能作为标识符使用，例如 `int`、`float`、`if`、`else`、`while` 等。

### 3.3 标识符与关键字的区别

标识符是程序员自定义的名称；关键字是 C++ 语言预定义的保留字，具有特定含义，不能作为标识符使用。

### 3.4 标识符的命名规则

- 必须以字母或下划线开头，后面可以跟字母、数字或下划线
- 不能与关键字重名
- 区分大小写

### 3.5 标识符的命名规范

| 类型 | 规范说明 | 示例 |
| --- | --- | --- |
| 变量 | 名字应具有描述性，能清楚表达用途 | `int age;` 表示年龄 |
| 函数 | 名字应具有描述性，能清楚表达功能 | `void printMessage();` 表示打印消息 |
| 类 | 名字应具有描述性，能清楚表达类的功能 | `class Person;` 表示人类 |
| 常量 | 名字应具有描述性，能清楚表达用途 | `const int MAX_AGE = 100;` 表示最大年龄 |

**命名风格**：命名风格应统一，常见的有驼峰命名法（`camelCase`）、下划线命名法（`snake_case`）等。

### 3.6 命名示例

```cpp
int studentAge;                   // 变量：表示学生年龄
void calculateSum();              // 函数：表示计算总和
class Car;                        // 类：表示汽车类
const int MAX_SPEED = 200;        // 常量：表示最大速度
```

### 3.7 命名注意事项

1. 避免使用单个字母作为标识符，除非在循环中使用计数器变量等特殊情况。
2. 避免使用下划线开头的标识符，因为在 C++ 中下划线开头的标识符通常用于实现细节，可能与标准库中的标识符冲突。
3. 避免使用与关键字相同的标识符，以免引起混淆。
4. 避免使用过长的标识符，以免影响代码的可读性。
5. 避免使用拼音或缩写作为标识符，以免影响代码的可读性和可维护性。

---

## 4. 数据类型

### 4.1 基本数据类型

| 类型 | 说明 | 示例 |
| --- | --- | --- |
| `int` | 整型 | `int a = 10;` |
| `float` | 单精度浮点型 | `float b = 3.14f;` |
| `double` | 双精度浮点型 | `double c = 3.141592653589793;` |
| `char` | 字符型 | `char d = 'A';` |
| `string` | 字符串型 | `string e = "Hello, World!";` |
| `bool` | 布尔型 | `bool flag = true;` |
| `void` | 空类型（无返回值） | `void f() { ... }` |

```cpp
void f() {                                        // 返回类型为 void 的函数
    cout << "This is a void function." << endl;
}
```

### 4.2 复合数据类型

**数组（array）**

```cpp
int arr[5] = {1, 2, 3, 4, 5};                     // 含 5 个元素的整型数组
```

**结构体（struct）**

```cpp
struct Person {
    string name;                                  // 姓名
    int age;                                      // 年龄
};

Person p = {"Alice", 20};                         // 定义并初始化结构体变量
```

**联合体（union）**

```cpp
union Data {
    int i;                                        // 整型
    float f;                                      // 浮点型
    char str[20];                                 // 字符数组
};
```

---

## 5. 数据输入 cin

```cpp
#include <iostream>
using namespace std;

int main()
{
    string str;
    cin >> str;
    cout << "您输入的字符串是：" << str << endl;
    return 0;
}
```

带提示信息的整数输入：

```cpp
int g;                                            // 定义一个整型变量 g
cout << "请输入一个整数：" << endl;
cin >> g;                                         // 从标准输入流读取一个整数
cout << "您输入的整数是：" << g << endl;
```

---

## 6. 小练习：猜数字

随机生成 1–5 的数字，循环让用户猜，直到猜对为止。

```cpp
#include <iostream>
#include <ctime>
using namespace std;

int main()
{
    srand((unsigned int)time(NULL));              // 用当前时间做随机种子

    int num = rand() % 5 + 1;                     // 生成 1~5 的随机数
    int bal = 0;
    while (1)
    {
        cin >> bal;
        if (bal > num) {
            cout << "过大了" << endl;
            continue;
        }
        else if (bal < num) {
            cout << "过小了" << endl;
            continue;
        }
        else if (num == bal) {
            cout << "恭喜您，猜对了" << endl;
            break;
        }
    }
    system("pause");
    return 0;
}
```

---

## 7. 手动编译的步骤

1. 打开命令提示符（Windows）或终端（Linux / Mac）。
2. 使用 `cd` 命令导航到包含 C++ 源文件的目录：

   ```bash
   cd C:\Projects\MyApp
   ```

3. 使用 `g++` 编译器编译源文件（假设源文件名为 `main.cpp`）：

   ```bash
   g++ -std=c++17 main.cpp -o MyApp
   ```

4. 编译成功后会生成可执行文件（Windows 上为 `MyApp.exe`，Linux / Mac 上为 `MyApp`），运行它：

   ```bash
   MyApp.exe        # Windows
   ./MyApp          # Linux / Mac
   ```

5. 如果编译过程中出现错误，编译器会显示错误信息。根据错误信息修改源代码，然后重新编译。
6. 如果有多个源文件，在编译命令中列出所有源文件：

   ```bash
   g++ -std=c++17 main.cpp utils.cpp -o MyApp
   ```

7. 如果使用了第三方库，可能需要指定库的路径和链接选项（以静态库 `libexample.a` 为例）：

   ```bash
   g++ -std=c++17 main.cpp -L/path/to/library -lexample -o MyApp
   ```

8. 编译完成后，在命令提示符或终端中运行生成的可执行文件，查看程序的输出结果。

---

## 8. 面向对象编程（OOP）

### 8.1 类和对象

**类的定义**

```cpp
class Person {
public:
    string name;                                  // 姓名
    int age;                                      // 年龄

    void introduce() {                            // 成员函数
        cout << "My name is " << name
             << ", I am " << age << " years old." << endl;
    }
};
```

**对象的创建与使用**

```cpp
Person p;                     // 创建一个 Person 类的对象 p
p.name = "Alice";             // 设置对象 p 的姓名
p.age = 20;                   // 设置对象 p 的年龄
p.introduce();                // 调用成员函数
```

### 8.2 封装

- **概念**：将数据和操作数据的函数绑定在一起，形成一个独立的单元。通过封装可以隐藏对象的内部实现细节，只暴露必要的接口给外部使用。
- **实现**：通过访问控制符 `public`、`protected`、`private` 实现。

| 访问控制符 | 说明 |
| --- | --- |
| `public` | 公有成员，可以被外部访问 |
| `protected` | 受保护成员，只能被派生类访问 |
| `private` | 私有成员，只能在类的内部访问 |

### 8.3 继承

- **概念**：一个类可以从另一个类派生出新的类，新的类称为派生类，原来的类称为基类。派生类可以继承基类的成员变量和成员函数，从而实现代码的复用。
- **实现**：在类定义中使用冒号（`:`）。

```cpp
class Student : public Person {                   // Student 类继承自 Person 类
public:
    string school;                                // 学校

    void introduce() {                            // 重写基类的 introduce 函数
        cout << "My name is " << name << ", I am " << age
             << " years old, I study at " << school << "." << endl;
    }
};
```

### 8.4 多态

- **概念**：同一个函数或操作在不同的对象上表现出不同的行为。可以通过函数重载、运算符重载和虚函数来实现。
- **实现**：通过虚函数实现。虚函数是在基类中使用关键字 `virtual` 声明的成员函数，派生类可以重写虚函数。

### 8.5 抽象

- **概念**：将对象的共性提取出来，形成一个抽象的类或接口，从而隐藏对象的具体实现细节。
- **实现**：通过纯虚函数实现，即在基类中用 `virtual` 声明、并在函数声明末尾加上 `= 0`。

```cpp
class Shape {
public:
    virtual void draw() = 0;                      // 纯虚函数（抽象类）
};

class Circle : public Shape {                     // Circle 类继承自 Shape 类
public:
    void draw() {                                 // 重写 draw 函数
        cout << "Drawing a circle." << endl;
    }
};

class Square : public Shape {                     // Square 类继承自 Shape 类
public:
    void draw() {                                 // 重写 draw 函数
        cout << "Drawing a square." << endl;
    }
};
```

### 8.6 接口

- **概念**：一组抽象的函数声明，用于定义类的行为规范，可以通过纯虚函数实现。
- **实现**：一个类可以实现多个接口，从而近似实现多重继承。

```cpp
class Drawable {
public:
    virtual void draw() = 0;
};

class Movable {
public:
    virtual void move() = 0;
};

class Shape : public Drawable, public Movable {   // 同时实现两个接口
public:
    void draw() {
        cout << "Drawing a shape." << endl;
    }
    void move() {
        cout << "Moving a shape." << endl;
    }
};
```

### 8.7 模板

- **概念**：一种通用的编程技术，可以在编译时生成不同类型的代码，从而实现代码复用。分为函数模板和类模板。
- **函数模板**

```cpp
template <typename T>
T add(T a, T b) {                                 // 通用加法函数
    return a + b;
}
```

- **类模板**

```cpp
template <typename T>
class Container {
public:
    void add(T item) {
        // 添加元素到容器中
    }
    T get(int index) {
        // 获取容器中指定索引的元素
    }
};
```

---

## 9. 命名空间

### 9.1 概念

一种用于组织代码的机制，可以把相关的类、函数和变量放在同一个命名空间中，从而避免命名冲突。通过关键字 `namespace` 定义。

### 9.2 定义

```cpp
namespace MyNamespace {
    class MyClass {
    public:
        void myFunction() {
            cout << "This is a function in MyNamespace." << endl;
        }
    };
}
```

### 9.3 使用

通过作用域解析运算符（`::`）访问命名空间中的类、函数和变量：

```cpp
MyNamespace::MyClass obj;
obj.myFunction();
```

### 9.4 嵌套

命名空间可以嵌套定义，形成层次结构：

```cpp
namespace OuterNamespace {
    namespace InnerNamespace {
        class MyClass {
        public:
            void myFunction() {
                cout << "This is a function in InnerNamespace." << endl;
            }
        };
    }
}
```

### 9.5 别名

```cpp
namespace IN = OuterNamespace::InnerNamespace;    // 定义命名空间别名 IN

IN::MyClass obj;
obj.myFunction();
```

### 9.6 匿名命名空间

没有名称的命名空间，用于限制其中内容的可见范围（仅当前文件内可用）：

```cpp
namespace {
    class MyClass {
    public:
        void myFunction() {
            cout << "This is a function in an anonymous namespace." << endl;
        }
    };
}
```

### 9.7 使用注意事项

1. 避免在头文件中使用 `using namespace` 语句，以免引起命名冲突。
2. 尽量使用作用域解析运算符（`::`）访问命名空间中的内容，以提高代码可读性。
3. 大型项目中，可以把相关的类、函数和变量放在同一个命名空间中，提高代码的组织性和可维护性。
4. 使用第三方库时，尽量避免将其命名空间与自己的命名空间混用，以免引起命名冲突。
5. 尽量避免使用过长的命名空间名称，以提高代码可读性和可维护性。

---

## 10. 综合示例：Box 体积计算

演示成员函数在类内声明、类外定义（用 `Box::` 限定）：

```cpp
#include <iostream>
using namespace std;

class Box
{
   public:
      double length;      // 长度
      double breadth;     // 宽度
      double height;      // 高度

      // 成员函数声明
      double get(void);
      void set( double len, double bre, double hei );
};

// 成员函数定义
double Box::get(void)
{
    return length * breadth * height;
}

void Box::set( double len, double bre, double hei)
{
    length = len;
    breadth = bre;
    height = hei;
}

int main( )
{
   Box Box1;              // 声明 Box1，类型为 Box
   Box Box2;              // 声明 Box2，类型为 Box
   Box Box3;              // 声明 Box3，类型为 Box
   double volume = 0.0;   // 用于存储体积

   // Box1 详述
   Box1.height = 5.0;
   Box1.length = 6.0;
   Box1.breadth = 7.0;

   // Box2 详述
   Box2.height = 10.0;
   Box2.length = 12.0;
   Box2.breadth = 13.0;

   // Box1 的体积（直接通过公有成员计算）
   volume = Box1.height * Box1.length * Box1.breadth;
   cout << "Box1 的体积：" << volume << endl;

   // Box2 的体积
   volume = Box2.height * Box2.length * Box2.breadth;
   cout << "Box2 的体积：" << volume << endl;

   // Box3 的体积（通过成员函数设置、获取）
   Box3.set(16.0, 8.0, 12.0);
   volume = Box3.get();
   cout << "Box3 的体积：" << volume << endl;

   return 0;
}
```

---

## 11. 文件操作

### 11.1 打开文件

用 `ifstream` 打开文件进行读取，用 `ofstream` 打开文件进行写入：

```cpp
#include <fstream>

ifstream inputFile("input.txt");      // 打开一个文件进行读取
ofstream outputFile("output.txt");    // 打开一个文件进行写入
```

### 11.2 关闭文件

```cpp
inputFile.close();
outputFile.close();
```

### 11.3 读取文件

可以用 `getline()` 读取一行文本，用 `>>` 运算符读取一个单词或一个数值：

```cpp
string line;
getline(inputFile, line);             // 读取一行字符串

int number;
inputFile >> number;                  // 读取一个数值
```

### 11.4 写入文件

用 `<<` 运算符把数据写入文件：

```cpp
outputFile << "Hello, World!" << endl;
```

### 11.5 异常处理

用 `try-catch` 处理文件操作中的异常：

```cpp
try {
    ifstream inputFile("input.txt");
    if (!inputFile) {
        throw runtime_error("无法打开文件");
    }
    // 读取文件内容
} catch (const runtime_error& e) {
    cerr << "错误：" << e.what() << endl;
}
```

### 11.6 二进制读写

用 `read()` 读取二进制数据，用 `write()` 写入二进制数据：

```cpp
char buffer[100];
inputFile.read(buffer, sizeof(buffer));
outputFile.write(buffer, sizeof(buffer));
```

### 11.7 随机访问

用 `seekg()` 设置读取位置，用 `seekp()` 设置写入位置：

```cpp
inputFile.seekg(0, ios::beg);         // 读取位置移到文件开头
outputFile.seekp(0, ios::end);        // 写入位置移到文件末尾
```

### 11.8 状态检查

| 函数 | 含义 |
| --- | --- |
| `good()` | 文件状态良好 |
| `eof()` | 到达文件末尾 |
| `fail()` | 读取失败 |
| `bad()` | 文件损坏 |

```cpp
if (inputFile.good()) { /* 文件状态良好 */ }
if (inputFile.eof())  { /* 到达文件末尾 */ }
if (inputFile.fail()) { /* 读取失败 */ }
if (inputFile.bad())  { /* 文件损坏 */ }
```

### 11.9 格式化输入输出

用 `<iomanip>` 中的函数进行格式化：

```cpp
#include <iomanip>
cout << setw(10) << left << "Name" << setw(5) << right << "Age" << endl;
```

### 11.10 其他进阶方向

- **多线程读写**：用 `std::thread` 创建多个线程，每个线程负责读取或写入文件的一部分数据，提高文件操作的效率。
- **压缩 / 解压缩**：借助第三方库（如 `zlib`）将文件压缩为 zip 格式，或把 zip 文件解压为原始文件。
- **加密 / 解密**：使用 AES、RSA 等加密算法对文件内容加密 / 解密。

### 11.11 完整示例：写文件

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    // 创建并打开文件
    ofstream outfile("example.txt");

    if (!outfile) {
        cerr << "无法打开文件！" << endl;
        return 1;
    }

    // 向文件写入内容
    outfile << "Hello C++" << '\n';
    outfile << "欢迎学习 C++ 文件操作" << '\n';
    outfile << "数字：" << 100 << '\n';

    // 关闭文件
    outfile.close();

    if (!outfile) {
        cerr << "文件写入或关闭失败！" << endl;
        return 1;
    }

    cout << "文件写入成功！" << endl;

    return 0;
}
```

---

## 附：整理说明

整理时发现原文有几处需要修正的地方，已在正文按正确写法记录：

| 位置 | 原文写法 | 说明 |
| --- | --- | --- |
| 1.3 `const` 与 `constexpr` 的区别 | "`const` 常量在编译时可以被修改" | 表述有误：`const` 是初始化后不可修改，只是不要求在编译期确定值；`constexpr` 才要求编译期可求值 |
| 4.1 基本类型 | 两个条目都编号为 1.4 | 已重排为 1.1–1.6，并补上 `string` 的独立编号 |
| 4.1 示例 | `string e` 与 `bool e` 重名 | 同一作用域内不能重名，正文示例已改用 `flag` |
| 11.3 读取文件 | `inputFile.getline(line, 100)`，其中 `line` 是 `string` | `istream::getline` 只接受 `char*`，读 `std::string` 应用 `getline(inputFile, line)` |
| 4.2 数组 | 标题写作 "array" | 示例是 C 风格内置数组；`std::array` 是另一回事，注意区分 |
