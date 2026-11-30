# CMake 学习笔记

> 适用环境：Windows + MinGW-w64（g++ 8.1.0）+ Ninja 1.13.2 + CMake 4.5.0
> 本文所有示例都在该环境下实际配置、编译、运行过，输出贴的是真实结果。

## 目录

- [1. 为什么需要 CMake](#1-为什么需要-cmake)
- [2. 安装与验证](#2-安装与验证)
- [3. 最小可运行示例](#3-最小可运行示例)
- [4. 构建目录与生成器](#4-构建目录与生成器)
- [5. CMakeLists.txt 基本语法](#5-cmakeliststxt-基本语法)
- [6. 常用命令速查](#6-常用命令速查)
- [7. 核心概念：目标 target](#7-核心概念目标-target)
- [8. PUBLIC / PRIVATE / INTERFACE](#8-public--private--interface)
- [9. 多文件项目实战](#9-多文件项目实战)
- [10. 静态库、动态库、接口库](#10-静态库动态库接口库)
- [11. C/C++ 标准与编译选项](#11-cc-标准与编译选项)
- [12. 构建类型与优化](#12-构建类型与优化)
- [13. 第三方库：find_package 与 FetchContent](#13-第三方库find_package-与-fetchcontent)
- [14. 多目录工程与 option](#14-多目录工程与-option)
- [15. 安装：install](#15-安装install)
- [16. CMakePresets.json](#16-cmakepresetsjson)
- [17. 在 VS Code 中使用](#17-在-vs-code-中使用)
- [18. 常用命令清单](#18-常用命令清单)
- [19. 常见报错与排查](#19-常见报错与排查)
- [20. 最佳实践](#20-最佳实践)
- [21. 速查卡](#21-速查卡)

---

## 1. 为什么需要 CMake

刚开始写 `hello.cpp`，一条命令就够了：

```bash
g++ hello.cpp -o hello
```

但项目一大，问题就来了：

| 手写 g++ 的痛点 | 说明 |
| --- | --- |
| 文件多了要全列出来 | `g++ a.cpp b.cpp c.cpp ... -o app`，加个文件就得改命令 |
| 头文件路径 | `-Iinclude`、`-Ithird_party/xxx` 越写越长 |
| 依赖库 | `-L... -l...`，Windows / Linux 写法还不一样 |
| 换平台要重写 | Visual Studio 用 `.sln`，Linux 用 Makefile |
| 增量编译 | 手写命令每次都全量编译 |
| 别人接手 | 得先问"你平时怎么编译的？" |

**CMake 解决的就是这些**：你只描述"这个项目由哪些文件组成、依赖谁"，它帮你生成对应平台的构建文件。

```text
CMakeLists.txt  --(cmake 配置)-->  build.ninja / Makefile / .sln
                                          |
                                    --(构建)-->  可执行文件 / 库
```

一句话：**CMake 是"生成构建系统"的工具，不是编译器**，编译还是交给 g++ / cl.exe。

---

## 2. 安装与验证

Windows 下常见三种装法：

| 方式 | 命令 / 说明 |
| --- | --- |
| Scoop | `scoop install cmake ninja` |
| winget | `winget install Kitware.CMake` |
| 官网安装包 | cmake.org 下载 `.msi`，安装时勾选"加入 PATH" |

验证：

```bash
cmake --version
ninja --version
g++ --version
```

本机实测：

```text
cmake version 4.5.0
1.13.2
g++.exe (x86_64-posix-seh-rev0, Built by MinGW-W64 project) 8.1.0
```

> ⚠️ **CMake 4.x 的一个坑**：从 4.0 起不再兼容 `cmake_minimum_required(VERSION 3.4)` 及更低的写法。
> 网上老教程里如果写 `VERSION 2.8` 或 `3.0`，直接抄会报错。本文统一写 **3.16**（一个安全的下限）。

---

## 3. 最小可运行示例

**目录结构**

```text
hello-cmake/
├── CMakeLists.txt
└── main.cpp
```

**CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.16)

project(hello LANGUAGES CXX)

add_executable(hello main.cpp)
```

**main.cpp**

```cpp
#include <iostream>

int main()
{
    std::cout << "Hello, CMake!" << std::endl;
    return 0;
}
```

**三步走**

```bash
# 1) 配置：读取 CMakeLists.txt，在 build/ 里生成构建文件
cmake -S . -B build

# 2) 构建：调用生成器把源码编成程序
cmake --build build

# 3) 运行（Windows）
.\build\hello.exe
```

Linux / macOS 上运行最后一步是 `./build/hello`。

> `-S .` 是源码目录（Source），`-B build` 是构建目录（Build）。这两个参数比"先 cd 进 build 再 cmake .."更清楚，推荐一直用。

---

## 4. 构建目录与生成器

### 4.1 源码目录与构建目录分离

CMake 强烈建议 **out-of-source build**：产物全部放进独立的 `build/`，源码目录保持干净。

```text
项目/
├── CMakeLists.txt
├── src/
└── build/          ← 配置和编译生成的东西都在这，可以随时整个删掉
```

- 切换 Debug / Release、换编译器，只要换个 `build-xxx/` 目录
- `.gitignore` 里加一行 `build/` 即可

### 4.2 生成器（Generator）

`-G` 指定用哪个构建系统：

| 生成器 | 适用 | 说明 |
| --- | --- | --- |
| `Ninja` | 全平台 | **推荐**，快、跨平台、输出简洁 |
| `MinGW Makefiles` | Windows + MinGW | 需要 `mingw32-make`（本机已装） |
| `Unix Makefiles` | Linux / macOS | 需要 `make` |
| `Visual Studio 17 2022` | Windows + VS | 生成 `.sln`，多配置 |

```bash
cmake -S . -B build -G Ninja
cmake -S . -B build -G "MinGW Makefiles"   # 名字带空格，要加引号
```

不指定 `-G` 时 CMake 会自己挑一个。Windows 上如果只装了 MinGW 而没装 Visual Studio，建议显式写 `-G Ninja`，省得它去找 MSVC。

> 同一个构建目录不能用两个不同的生成器，否则报 `Does not match the generator used previously`。换生成器请换目录或删掉 `build/`。

---

## 5. CMakeLists.txt 基本语法

CMake 语言很像"脚本"：**从上到下顺序执行**，每条命令做一件事。

### 5.1 命令与参数

```cmake
命令名(参数1 参数2 参数3)

# 参数带空格就加引号
set(MY_MSG "hello cmake")
```

- 命令名**大小写不敏感**，但习惯一律小写（`add_executable` 而不是 `ADD_EXECUTABLE`）
- 参数用**空格**分隔，不是逗号
- `#` 开头是注释，`#[[ ... ]]` 是多行注释

### 5.2 变量

```cmake
set(SRC_DIR src)              # 定义变量
set(MY_LIST a.cpp b.cpp)      # 多个值 = 列表
message(STATUS "SRC_DIR = ${SRC_DIR}")   # 用 ${} 取值

list(APPEND MY_LIST c.cpp)    # 往列表追加
list(LENGTH MY_LIST n)
```

### 5.3 条件与循环

```cmake
option(USE_OPENMP "启用 OpenMP" OFF)

if(USE_OPENMP)
    message(STATUS "OpenMP 已启用")
elseif(WIN32)
    message(STATUS "Windows 平台")
else()
    message(STATUS "其他平台")
endif()

foreach(f a.cpp b.cpp)
    message(STATUS "源文件: ${f}")
endforeach()
```

常用内置变量：

| 变量 | 含义 |
| --- | --- |
| `CMAKE_SOURCE_DIR` | 顶层源码目录 |
| `CMAKE_CURRENT_SOURCE_DIR` | 当前 CMakeLists.txt 所在目录 |
| `CMAKE_BINARY_DIR` / `CMAKE_CURRENT_BINARY_DIR` | 构建目录 |
| `PROJECT_NAME` / `PROJECT_VERSION` | `project()` 里定义的值 |
| `CMAKE_CXX_COMPILER_ID` | 编译器厂商（`GNU`、`Clang`、`MSVC`） |
| `WIN32` / `UNIX` / `APPLE` | 平台判断 |

### 5.4 作用域

- 变量是**目录级**的：`add_subdirectory()` 进入子目录时继承父目录变量
- 子目录里 `set()` 的变量**默认不会传回父目录**（要用 `PARENT_SCOPE`）
- `target_*` 系列设置的属性挂在 target 上，会沿着依赖关系传递，这是 CMake 推荐的写法

---

## 6. 常用命令速查

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `cmake_minimum_required` | 声明最低 CMake 版本，**必须第一行** | `(VERSION 3.16)` |
| `project` | 定义项目名、版本、语言 | `(MyApp VERSION 1.0 LANGUAGES CXX)` |
| `add_executable` | 生成可执行文件 | `(app src/main.cpp)` |
| `add_library` | 生成库 | `(mylib STATIC src/lib.cpp)` |
| `add_subdirectory` | 加入子目录的 CMakeLists | `(src)` |
| `target_include_directories` | 头文件搜索路径 | `(mylib PUBLIC include)` |
| `target_link_libraries` | 链接库 | `(app PRIVATE mylib)` |
| `target_compile_options` | 编译选项 | `(app PRIVATE -Wall -Wextra)` |
| `target_compile_definitions` | 预处理宏 | `(app PRIVATE DEBUG=1)` |
| `target_compile_features` | 要求语言特性 | `(app PRIVATE cxx_std_17)` |
| `set` | 设置变量 | `(CMAKE_BUILD_TYPE Release)` |
| `option` | 布尔开关 | `(BUILD_TESTS "构建测试" ON)` |
| `message` | 输出信息 | `(STATUS "msg")` |
| `find_package` | 查找外部依赖 | `(Threads REQUIRED)` |
| `install` | 定义安装规则 | `(TARGETS app DESTINATION bin)` |
| `configure_file` | 生成配置文件 | `(config.h.in config.h)` |
| `file` | 文件操作 | `(GLOB SRC "src/*.cpp")` |

> 旧的全局命令 `include_directories()`、`add_definitions()`、`link_directories()`、`add_compile_options()` 仍能用，但**不推荐**——它们污染整个目录，容易出玄学问题。优先用 `target_*`。

---

## 7. 核心概念：目标 target

**target 是 CMake 现代写法的中心**：由 `add_executable()` 或 `add_library()` 创建，之后所有配置都"挂在"它身上。

```cmake
add_library(math_utils STATIC src/math_utils.cpp)   # ← 一个 target
add_executable(my_app src/main.cpp)                 # ← 另一个 target

# 库需要 include 目录 → 设给库
target_include_directories(math_utils PUBLIC include)

# 程序需要用库 → 连起来（include 路径会自动传过来）
target_link_libraries(my_app PRIVATE math_utils)
```

好处：

1. **每个 target 独立配置**，互不干扰
2. **依赖会自动传递**：`my_app` 链接 `math_utils` 后，自动获得它 PUBLIC 的 include 路径
3. **可组合**：可执行文件、静态库、动态库、接口库都能用同一套语法

---

## 8. PUBLIC / PRIVATE / INTERFACE

这三个关键字回答同一个问题：**这条设置，要不要传给"链接我的人"？**

| 关键字 | 自己用？ | 传给依赖我的 target？ | 典型场景 |
| --- | --- | --- | --- |
| `PRIVATE` | ✅ | ❌ | 内部实现要用的宏、警告选项 |
| `PUBLIC` | ✅ | ✅ | 库的 `include/` 目录（外部也得能找头文件） |
| `INTERFACE` | ❌ | ✅ | 纯头文件库、只想给使用者加的东西 |

举例：

```cmake
add_library(greet STATIC greet.cpp)

# 头文件目录：使用者也需要 → PUBLIC
target_include_directories(greet PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)

# 警告选项：只是自己编译时想要 → PRIVATE
target_compile_options(greet PRIVATE -Wall -Wextra)
```

**头文件库（只有 .h）**用 `INTERFACE`：

```cmake
add_library(my_header_only INTERFACE)
target_include_directories(my_header_only INTERFACE include)
target_link_libraries(app PRIVATE my_header_only)
```

> 记忆口诀：**PRIVATE 自己享受，PUBLIC 一起享受，INTERFACE 只让别人享受。**

---

## 9. 多文件项目实战

最经典的"一个库 + 一个程序"结构（本节代码已实测通过）：

```text
myproject/
├── CMakeLists.txt
├── include/
│   └── math_utils.h
└── src/
    ├── math_utils.cpp
    └── main.cpp
```

**CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.16)

project(MyProject VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 1) 静态库：把功能代码编成库
add_library(math_utils STATIC src/math_utils.cpp)
target_include_directories(math_utils PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)

# 2) 可执行文件：链接这个库
add_executable(my_app src/main.cpp)
target_link_libraries(my_app PRIVATE math_utils)

# 打印一些配置信息（排查问题时很有用）
message(STATUS "Project: ${PROJECT_NAME} ${PROJECT_VERSION}")
message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "Compiler: ${CMAKE_CXX_COMPILER_ID} ${CMAKE_CXX_COMPILER_VERSION}")

install(TARGETS my_app RUNTIME DESTINATION bin)
```

**include/math_utils.h**

```cpp
#pragma once

int add(int a, int b);
int multiply(int a, int b);
```

**src/math_utils.cpp**

```cpp
#include "math_utils.h"

int add(int a, int b)
{
    return a + b;
}

int multiply(int a, int b)
{
    return a * b;
}
```

**src/main.cpp**

```cpp
#include <iostream>
#include "math_utils.h"

int main()
{
    std::cout << "add(2, 3) = " << add(2, 3) << '\n';
    std::cout << "multiply(4, 5) = " << multiply(4, 5) << '\n';
    return 0;
}
```

**构建与运行**

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
.\build\my_app.exe
```

实测输出：

```text
-- Project: MyProject 1.0.0
-- Build type: Release
-- Compiler: GNU 8.1.0
-- Configuring done (0.4s)
-- Generating done (0.1s)
-- Build files have been written to: .../build
[1/4] Building CXX object CMakeFiles/math_utils.dir/src/math_utils.cpp.obj
[2/4] Linking CXX static library libmath_utils.a
[3/4] Building CXX object CMakeFiles/my_app.dir/src/main.cpp.obj
[4/4] Linking CXX executable my_app.exe

add(2, 3) = 5
multiply(4, 5) = 20
```

> 注意 `main.cpp` 里是 `#include "math_utils.h"` 而不是 `#include "../include/math_utils.h"` ——因为 `target_include_directories(... PUBLIC include)` 把 `include/` 加进了搜索路径。**写相对路径 `../` 是新手最常犯的错**。

---

## 10. 静态库、动态库、接口库

```cmake
add_library(name STATIC  src/lib.cpp)   # 静态库：.a（Windows MinGW）/ .lib（MSVC）
add_library(name SHARED  src/lib.cpp)   # 动态库：.dll + .a（MinGW）/ .dll + .lib（MSVC）
add_library(name INTERFACE)             # 接口库：无源文件，只传递设置
add_library(name MODULE  src/lib.cpp)   # 插件：运行时 dlopen / LoadLibrary
```

不写类型时，由 `BUILD_SHARED_LIBS` 决定：

```cmake
set(BUILD_SHARED_LIBS OFF)   # 默认值：不加 STATIC 也是静态库
```

| 类型 | 优点 | 缺点 |
| --- | --- | --- |
| STATIC | 部署简单，单个 exe | 体积大，多个程序重复包含 |
| SHARED | 多程序共享、可单独更新 | 要带 dll，符号导出麻烦 |
| INTERFACE | 纯头文件库最轻量 | 没有实现代码 |

> Windows 上做 SHARED 库，类 / 函数需要 `__declspec(dllexport)`；不想写就用 `set(CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS ON)` 让 CMake 自动导出（对 C++ 类不完美）。

---

## 11. C/C++ 标准与编译选项

### 11.1 指定标准

**全局方式**（简单，适合小项目）：

```cmake
set(CMAKE_CXX_STANDARD 17)          # C 语言对应 CMAKE_C_STANDARD
set(CMAKE_CXX_STANDARD_REQUIRED ON) # 找不到 17 就报错，而不是降级
set(CMAKE_CXX_EXTENSIONS OFF)       # 不用 gnu++17 扩展，用标准 c++17
```

**按 target 方式**（更精确，推荐）：

```cmake
target_compile_features(my_app PRIVATE cxx_std_17)
# 或者需要某个具体特性
target_compile_features(my_app PRIVATE cxx_lambda_init_captures)
```

### 11.2 警告选项

```cmake
target_compile_options(my_app PRIVATE -Wall -Wextra)
```

要兼顾 MSVC 时用**生成器表达式**：

```cmake
target_compile_options(my_app PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall;-Wextra>
    $<$<CXX_COMPILER_ID:MSVC>:/W4>)
```

### 11.3 宏定义

```cmake
target_compile_definitions(my_app PRIVATE
    DEBUG_MODE=1
    APP_VERSION="1.0")
```

等价于在源码里 `#define DEBUG_MODE 1`，命令行上是 `-DDEBUG_MODE=1`。

### 11.4 C 语言项目

`.c` 文件把语言写成 `C` 即可：

```cmake
cmake_minimum_required(VERSION 3.16)
project(c_demo LANGUAGES C)

set(CMAKE_C_STANDARD 11)
add_executable(c_demo main.c)
```

---

## 12. 构建类型与优化

| 构建类型 | 典型编译选项（GCC/Clang） | 用途 |
| --- | --- | --- |
| `Debug` | `-g` | 断点调试，不做优化 |
| `Release` | `-O3 -DNDEBUG` | 发布，追求速度 |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | 优化 + 保留调试信息 |
| `MinSizeRel` | `-Os -DNDEBUG` | 追求体积最小 |

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

**单配置 vs 多配置生成器：**

| 生成器 | 特点 | 指定方式 |
| --- | --- | --- |
| Ninja、MinGW Makefiles、Unix Makefiles | 一个构建目录一种类型 | `-DCMAKE_BUILD_TYPE=Release` |
| Visual Studio、Xcode | 一个工程包含所有类型 | `cmake --build build --config Release` |

> ⚠️ `CMAKE_BUILD_TYPE` 不写时是**空字符串**，也就是既不优化也没有 `-g`。所以别偷懒，Debug / Release 明确写出来（或用第 16 节的 preset 固化）。

---

## 13. 第三方库：find_package 与 FetchContent

### 13.1 `find_package`：找系统里已安装的库

以线程库为例（已实测）：

```cmake
cmake_minimum_required(VERSION 3.16)
project(ThreadDemo LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Threads REQUIRED)

add_executable(thread_demo main.cpp)
target_link_libraries(thread_demo PRIVATE Threads::Threads)
```

```cpp
#include <iostream>
#include <thread>

int main()
{
    std::thread t([] { std::cout << "hello from thread" << std::endl; });
    t.join();
    return 0;
}
```

`find_package` 两种模式：

| 模式 | 查找依据 | 常见于 |
| --- | --- | --- |
| `MODULE` | `FindXXX.cmake`（CMake 自带或自己写的） | `Threads`、`ZLIB` |
| `CONFIG` | 库自带的 `XXXConfig.cmake` | `OpenCV`、`fmt`、`Qt6` |

找不到时：

```bash
# 告诉 CMake 去哪个前缀找（Windows 装库的目录）
cmake -S . -B build -DCMAKE_PREFIX_PATH="D:/libs/opencv"
```

命名空间目标（`Threads::Threads`、`fmt::fmt`）带上了 include 路径、编译选项等，直接 `target_link_libraries` 即可，无需再手写 `-I` / `-L`。

### 13.2 `FetchContent`：构建时自动下载

```cmake
include(FetchContent)

FetchContent_Declare(
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG        10.2.1
)
FetchContent_MakeAvailable(fmt)

target_link_libraries(my_app PRIVATE fmt::fmt)
```

适合"不想手动装库"的场景，缺点是需要网络，首次配置较慢。（本机未联网实测这节。）

---

## 14. 多目录工程与 option

项目变大后按模块拆目录，每个目录一个 `CMakeLists.txt`（本节已实测）：

```text
multidemo/
├── CMakeLists.txt
├── app/
│   ├── CMakeLists.txt
│   └── main.cpp
└── lib/
    ├── CMakeLists.txt
    ├── greet.cpp
    └── include/
        └── greet.h
```

**顶层 CMakeLists.txt**：只做"全局设置 + 拉子目录"

```cmake
cmake_minimum_required(VERSION 3.16)
project(MultiDemo VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(BUILD_APP "是否编译可执行程序" ON)

add_subdirectory(lib)

if(BUILD_APP)
    add_subdirectory(app)
endif()
```

**lib/CMakeLists.txt**

```cmake
add_library(greet STATIC greet.cpp)
target_include_directories(greet PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_compile_options(greet PRIVATE -Wall -Wextra)
```

**app/CMakeLists.txt**

```cmake
add_executable(hello_app main.cpp)
target_link_libraries(hello_app PRIVATE greet)

install(TARGETS hello_app RUNTIME DESTINATION bin)
```

构建：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
.\build\app\hello_app.exe
```

实测输出：

```text
[1/4] Building CXX object app/CMakeFiles/hello_app.dir/main.cpp.obj
[2/4] Building CXX object lib/CMakeFiles/greet.dir/greet.cpp.obj
[3/4] Linking CXX static library lib\libgreet.a
[4/4] Linking CXX executable app\hello_app.exe

Hello, CMake!
```

**`option` 的用法**：命令行传 `ON` / `OFF` 控制开关

```bash
cmake -S . -B build -DBUILD_APP=OFF   # 只编库，不编程序
```

> 注意 `-D` 后面**变量名要大写原样写**，等号两边不能有空格。

---

## 15. 安装：install

`install()` 定义"编译好之后拷到哪里"：

```cmake
install(TARGETS hello_app RUNTIME DESTINATION bin)          # 可执行文件
install(TARGETS greet     ARCHIVE DESTINATION lib)          # 静态库
install(TARGETS greet     LIBRARY DESTINATION lib)          # 动态库
install(FILES include/greet.h DESTINATION include)          # 头文件
```

执行安装（可指定前缀，实测输出）：

```bash
cmake --install build --prefix dist
```

```text
-- Install configuration: "Debug"
-- Installing: .../dist/bin/hello_app.exe
```

- `DESTINATION` 是**相对于安装前缀**的路径
- `--prefix` 不写时用 `CMAKE_INSTALL_PREFIX`（Windows 默认在 `C:/Program Files/...`，可能要管理员权限，建议自己指定）
- 只想打包给别人：配合 CPack（`include(CPack)`）生成 zip / installer

---

## 16. CMakePresets.json

每次都手敲 `-G Ninja -DCMAKE_BUILD_TYPE=Debug -B build/dev`，迟早会写错。**Preset 把这些参数固化进 JSON，还能被 VS Code 直接读取。**

放在项目根目录，和 `CMakeLists.txt` 同级：

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "dev",
      "displayName": "Debug (Ninja + GCC)",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/dev",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
      }
    },
    {
      "name": "release",
      "inherits": "dev",
      "displayName": "Release",
      "binaryDir": "${sourceDir}/build/release",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release"
      }
    }
  ],
  "buildPresets": [
    { "name": "dev", "configurePreset": "dev" },
    { "name": "release", "configurePreset": "release" }
  ]
}
```

用法：

```bash
cmake --list-presets            # 查看有哪些 preset（实测）
cmake --preset dev              # 配置
cmake --build --preset dev      # 构建
.\build\dev\my_app.exe
```

实测输出：

```text
Available configure presets:

  "dev"     - Debug (Ninja + GCC)
  "release" - Release
```

| 字段 | 含义 |
| --- | --- |
| `version` | preset 文件格式版本（6 需要 CMake ≥ 3.25；4.5 支持） |
| `binaryDir` | 对应命令行 `-B` |
| `generator` | 对应 `-G` |
| `cacheVariables` | 对应 `-D...` |
| `inherits` | 继承另一个 preset，避免重复 |
| `buildPresets` | 构建预设，省掉 `--build build/dev` |

---

## 17. 在 VS Code 中使用

### 方式一：CMake Tools 扩展（推荐）

1. 安装扩展 **CMake Tools**（ms-vscode.cmake-tools）
2. `Ctrl + Shift + P` → `CMake: Select a Kit` → 选 **GCC 8.1.0 (mingw64)**
3. 底部状态栏出现：`Build` / `Debug` / `Run` 按钮
4. `CMake: Select Variant` 切 Debug / Release

关键设置（`.vscode/settings.json`）：

```json
{
  "cmake.generator": "Ninja",
  "cmake.buildDirectory": "${workspaceFolder}/build",
  "cmake.configureOnOpen": true,
  "cmake.showOptionsMovedNotification": false
}
```

有 `CMakePresets.json` 时，扩展会优先读 preset，状态栏可以直接选 `dev` / `release`。

### 方式二：tasks.json 调用命令行

不想装扩展，就把命令包装成任务（`Ctrl + Shift + B` 一键构建）：

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "cmake configure",
      "type": "shell",
      "command": "cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug"
    },
    {
      "label": "cmake build",
      "type": "shell",
      "command": "cmake --build build",
      "group": { "kind": "build", "isDefault": true },
      "dependsOn": "cmake configure",
      "problemMatcher": ["$gcc"]
    }
  ]
}
```

`problemMatcher: ["$gcc"]` 让错误直接显示在"问题"面板里，点一下就跳到出错行。

---

## 18. 常用命令清单

| 命令 | 作用 |
| --- | --- |
| `cmake -S . -B build` | 配置（源码在当前目录，构建到 `build/`） |
| `cmake -S . -B build -G Ninja` | 指定生成器 |
| `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release` | 指定构建类型 |
| `cmake -S . -B build -DCMAKE_PREFIX_PATH=D:/libs` | 指定库搜索前缀 |
| `cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON` | 生成 `compile_commands.json`（给 clangd / 代码补全用） |
| `cmake --build build` | 构建 |
| `cmake --build build -j 8` | 并行构建（8 线程） |
| `cmake --build build --target my_app` | 只构建某个 target |
| `cmake --build build --target clean` | 清理产物（Ninja 下也已实测可用） |
| `cmake --install build --prefix dist` | 安装到 `dist/` |
| `cmake --preset dev` / `cmake --build --preset dev` | 用 preset 配置 / 构建 |
| `cmake --list-presets` | 列出所有 preset |
| `cmake --fresh -S . -B build` | 忽略旧缓存重新配置（CMake ≥ 3.24） |
| `cmake --help-module <模块名>` | 查模块文档，如 `cmake --help-module FindThreads` |
| `cmake -LA -N build` | 列出所有缓存变量 |
| `rm -rf build`（PowerShell: `Remove-Item -Recurse -Force build`） | 玄学问题的万能解法 |

---

## 19. 常见报错与排查

| 报错 / 现象 | 原因 | 解决 |
| --- | --- | --- |
| `Compatibility with CMake < 3.5 has been removed` | CMake 4.x + 老版本号声明 | 把 `cmake_minimum_required` 改成 `VERSION 3.16` 及以上 |
| `fatal error: xxx.h: No such file or directory` | 没告诉 CMake 头文件在哪 | 加 `target_include_directories(target PUBLIC include)` |
| `undefined reference to 'xxx'` | 函数只声明没实现，或库没链接 / 源文件没加进来 | 检查 `add_executable` 是否漏了 `.cpp`；检查 `target_link_libraries` |
| `undefined reference` 只在链接阶段出现 | 库的顺序或作用域错了 | 用 `PRIVATE`/`PUBLIC` 明确链接关系，优先用命名空间目标 |
| `Does not match the generator used previously` | 同一构建目录换了 `-G` | 换目录或删掉 `build/` 重新配置 |
| `CMakeCache.txt directory ... is different` | 构建目录被移动 / 复制 | 删掉 `build/` 重来 |
| `No CMAKE_CXX_COMPILER could be found` | 编译器不在 PATH，或 Kit 没选 | 把 MinGW 的 `bin` 加进 PATH；VS Code 里重选 Kit |
| `Could not create named generator Ninja` | 没装 ninja | `scoop install ninja`，或改用 `-G "MinGW Makefiles"` |
| 改了 CMakeLists.txt 没生效 | `file(GLOB)` 不会因新增文件自动重配置 | 改用 `CONFIGURE_DEPENDS`，或手动重跑 configure |
| 程序跑起来提示缺 `xxx.dll` | 动态库不在搜索路径 | 把 dll 拷到 exe 同目录，或加进 PATH |
| 中文路径 / 空格路径报错 | 路径解析问题 | 项目放在纯英文、无空格路径下（最省心） |
| 设置了 `CMAKE_BUILD_TYPE` 但没优化 | 用了多配置生成器（VS） | 改用 `cmake --build build --config Release` |

**排查三板斧：**

```bash
cmake -S . -B build --fresh          # 1) 清缓存重配
cmake --build build --verbose        # 2) 看真实执行的编译命令
cmake -LA -N build                   # 3) 看缓存变量到底是什么值
```

---

## 20. 最佳实践

1. **版本号写 3.16+**，别抄老教程的 `2.8`
2. **只用 target 系列命令**（`target_*`），少用全局的 `include_directories` / `link_directories`
3. **把 include 路径设给"提供头文件的库"**，用 `PUBLIC`；用的人什么都不用配
4. **不要用 `file(GLOB)` 收集源文件**——新增文件不会自动重新配置，调试起来很迷惑；老项目用就加 `CONFIGURE_DEPENDS`
5. **坚持 out-of-source build**，`build/` 写进 `.gitignore`
6. **显式声明标准**（`CMAKE_CXX_STANDARD` 或 `target_compile_features`），不要手写 `-std=c++17`
7. **每个 target 单独设选项**，不要为了一个文件改全局 flags
8. **顶层 CMakeLists.txt 保持简洁**：`cmake_minimum_required` + `project` + 全局设置 + `add_subdirectory`
9. **用 `CMakePresets.json` 固化参数**，团队 / 换机都能一键复现
10. **`-Wall -Wextra` 从第一天就开**，早发现隐患
11. **构建产物永远不进版本库**（`build/`、`out/`、`bin/`）
12. **路径统一用 `/`**，CMake 里反斜杠是转义字符，`D:\libs` 会出问题

---

## 21. 速查卡

```cmake
cmake_minimum_required(VERSION 3.16)      # 必须第一行
project(MyApp VERSION 1.0 LANGUAGES CXX)  # C 语言用 LANGUAGES C

set(CMAKE_CXX_STANDARD 17)                # 标准
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(core STATIC src/core.cpp)                     # 库
target_include_directories(core PUBLIC include)            # 头文件（会传递）
target_compile_options(core PRIVATE -Wall -Wextra)         # 只自己用

add_executable(app src/main.cpp)                          # 程序
target_link_libraries(app PRIVATE core)                   # 链接库

install(TARGETS app RUNTIME DESTINATION bin)              # 安装规则
```

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release   # 配置
cmake --build build -j 8                                  # 构建
.\build\app.exe                                           # 运行
cmake --install build --prefix dist                       # 安装
```

---

## 附：本文验证记录

以下示例在本机（CMake 4.5.0 / Ninja 1.13.2 / MinGW g++ 8.1.0）实际跑通：

| 示例 | 验证内容 |
| --- | --- |
| 第 3 节 最小示例 | 配置、构建、运行 |
| 第 9 节 多文件项目 | 静态库 + 可执行文件、`PUBLIC` 头文件传递、`CMAKE_BUILD_TYPE` |
| 第 13 节 Threads | `find_package(Threads REQUIRED)` + `Threads::Threads` 链接与运行 |
| 第 14 节 多目录工程 | `add_subdirectory`、`option(BUILD_APP)`、`install` 到 `dist/` |
| 第 16 节 preset | `cmake --preset dev`、`cmake --build --preset dev`、`--list-presets` |
| 第 18 节 命令 | `--build --target clean`、`-j`、`-G "MinGW Makefiles"` 均可用 |

> 第 13.2 节 `FetchContent` 与第 17 节 VS Code 配置属于说明性内容，未做运行验证。
