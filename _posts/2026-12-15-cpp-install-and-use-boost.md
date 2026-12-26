---
title: 【C++】Boost库安装与使用
date: 2026-12-15 22:02:46 +0800
categories: [C/C++]
tags: [cpp, boost, cmake]
---
## 1.Boost库简介
Boost是一个开源免费、高质量、可移植的C++库集合，旨在使C++开发更加高效。目前Boost已有180多个库，涵盖了算法和数据结构、文本处理、数学和数值计算、I/O、内存管理、并发编程等[多种编程任务](https://www.boost.org/doc/user-guide/intro.html#library-categories)。其中许多库已被纳入C++标准库，如智能指针`shared_ptr`、正则表达式库regex、时间库chrono等。

* 官方网站：<https://www.boost.org/>
* 源代码：<https://github.com/boostorg/boost>
* 库完整列表：<https://www.boost.org/libraries/latest/list/>

Boost库可分为两类，这会影响后续的安装与使用方式：
* 仅头文件(header-only)库：如Boost.Algorithm，只需包含对应头文件即可。
* 编译库：如Boost.Filesystem，需要事先编译出库文件，并与应用程序链接。

注：仅头文件库的列表参见[BoostConfig.cmake](https://github.com/boostorg/boost_install/blob/develop/BoostConfig.cmake)中的变量`__boost_hdronly_libraries`。

本文将介绍Boost库的两种安装方式以及两种使用方式。

## 2.安装
官方文档：[Getting Started](https://www.boost.org/doc/user-guide/getting-started.html)

安装Boost库唯一的前置条件是C++编译器，GCC、Clang、MSVC等主流编译器都支持。

### 2.1 使用包管理器安装
这是安装Boost库最简单的方式，适合大多数开发场景。

以Ubuntu系统为例，可以使用包管理器`apt`：

```shell
sudo apt update
sudo apt install libboost-all-dev
```

安装完成后，头文件位于/usr/include/boost目录，库文件位于/usr/lib/x86_64-linux-gnu目录（具体路径因架构而异）。

```
usr/
  include/
    boost/
      algorithm/
        algorithm.hpp
        ...
      ...
  lib/
    x86_64-linux-gnu/
      libboost_atomic.a
      libboost_atomic.so
      ...
```

验证安装是否成功：

```shell
cat /usr/include/boost/version.hpp | grep "BOOST_LIB_VERSION"
```

上述头文件和库文件目录是GCC编译器的默认搜索路径，无需额外配置。

### 2.2 从源代码安装
如果系统仓库的Boost版本过旧，或者需要特定版本，可以从源代码安装。

本节将介绍如何用CMake构建并安装Boost库。另外，也可以用Boost官方支持的构建系统[B2](https://www.bfgroup.xyz/b2/)，用法参见官方文档[Getting Started - From Source](https://www.boost.org/doc/user-guide/getting-started.html#from-source)。

#### 第1步：下载源代码
Boost官网[下载页](https://www.boost.org/releases/latest/)提供的压缩包只适合用B2构建，**不能直接用CMake构建**。因为发布包把头文件集中到了boost目录，而根目录中没有CMakeLists.txt文件，其目录结构如下。

```
boost_1_93_0/
  boost/
    algorithm/
      algorithm.hpp
      ...
    ...
  doc/
  libs/
  ...
  # No CMakeLists.txt
```

为了用CMake构建Boost，必须从GitHub克隆完整仓库（含子模块）：

```shell
git clone --recurse-submodules -b boost-1.93.0 https://github.com/boostorg/boost.git boost_1_93_0
```

或者在[GitHub Releases](https://github.com/boostorg/boost/releases)页面下载适用于CMake的压缩包（例如[boost-1.93.0-cmake.7z](https://github.com/boostorg/boost/releases/download/boost-1.93.0/boost-1.93.0-cmake.7z)）。解压后的目录结构如下，其中头文件位于各库的libs/xxx/include目录，根目录包含CMakeLists.txt文件。

```
boost-1.93.0/
  doc/
  libs/
    algorithm/
      CMakeLists.txt
      include/
        boost/algorithm/
          algorithm.hpp
          ...
      ...
    ...
  CMakeLists.txt
  ...
```

#### 第2步：构建
克隆或下载完成后就可以开始构建了。进入代码根目录（如boost-1.93.0），执行以下命令：

```shell
# (1) Create build directory
mkdir build && cd build

# (2) Configure
cmake -S ..

# (3) Build
cmake --build .
```

构建完成后，编译好的库文件将位于build/stage/lib目录中：

```
boost-1.93.0/
  build/stage/lib/
    libboost_atomic.a
    ...
```

注：
* 要指定Debug/Release构建模式：
  * 对于单配置生成器（如Unix Makefiles），在配置命令(2)中添加选项`-DCMAKE_BUILD_TYPE=Release`
  * 对于多配置生成器（如Visual Studio），在构建命令(3)中添加选项`--config Release`
* 默认情况下生成静态链接库。要生成动态链接库，在配置命令(2)中添加选项：`-DBUILD_SHARED_LIBS=ON`
* 在Windows中，配置命令(2)使用的变量`BOOST_INSTALL_LAYOUT`默认值为`versioned`，头文件安装目录会包含一个子目录（如boost-1_93），库文件名会包含一些后缀（如libboost_atomic-vc143-mt-gd-x64-1_93.lib，否则MSVC编译器会找不到库文件）。
* 构建过程可配置的其他CMake变量参见[Boost CMake support infrastructure - Configuration variables](https://github.com/boostorg/cmake/blob/develop/README.md#configuration-variables)。

#### 第3步：安装
构建完成后，就可以将头文件和生成的库文件安装到指定位置，以供编译器使用。

在上述构建目录build中执行以下命令，可以通过`--prefix`选项指定安装目录（这里假定为/usr/local）：

```shell
sudo cmake --install . --prefix /usr/local
```

注：对于多配置生成器，安装命令也要添加`--config`选项，并与构建命令保持一致。

安装完成后，头文件和库文件分别位于安装目录中的include和lib目录：

```
/usr/local/
  include/
    boost/
      algorithm/
        algorithm.hpp
        ...
      ...
  lib/
    libboost_atomic.a
    ...
```

在自己的项目中使用Boost库时，需要将这两个目录分别添加到编译器的头文件和库文件搜索路径。

## 3.在项目中使用Boost库
安装完成后，就可以在自己的项目中使用Boost库了。本节将介绍两种方式：使用CMake的`find_package`命令，以及命令行手动编译。

### 3.1 CMake + find_package
为了在CMake项目中使用Boost库，可以使用`find_package`命令查找Boost库，并链接所需的库对应的依赖目标。

#### 3.1.1 仅头文件库
首先来看一个使用仅头文件库的例子。下面的程序从标准输入读取一系列整数，使用[Boost.Lambda](https://www.boost.org/library/latest/lambda/)库将每个数字乘以3，之后打印到标准输出。将其保存在名为example.cpp的文件中。

```cpp
#include <algorithm>
#include <iostream>

#include <boost/lambda/lambda.hpp>

using namespace boost::lambda;

int main() {
    using in = std::istream_iterator<int>;
    std::for_each(in(std::cin), in(), std::cout << _1 * 3 << " ");
}
```

接下来使用CMake编译该程序，CMakeLists.txt文件如下：

```cmake
cmake_minimum_required(VERSION 3.15)
project(MyProject)

set(CMAKE_CXX_STANDARD 17)

find_package(Boost REQUIRED)
message("Boost version: ${Boost_VERSION}")
message("Boost_INCLUDE_DIRS: ${Boost_INCLUDE_DIRS}")
message("Boost_LIBRARY_DIRS: ${Boost_LIBRARY_DIRS}")
message("Boost_LIBRARIES: ${Boost_LIBRARIES}")

add_executable(example example.cpp)
target_link_libraries(example Boost::boost)
```

`find_package(Boost)`命令用于定位Boost的头文件和库文件。`Boost::boost`（或其别名`Boost::headers`）是仅头文件库的依赖目标，链接它等同于把Boost的头文件目录添加到编译选项中，从而`#include`指令能够找到boost/lambda/lambda.hpp文件。

将上述两个文件放在同一个目录中，并执行以下命令编译示例程序：

```shell
cmake -S . -B build -DBoost_ROOT=/path/to/boost
cmake --build build
```

`Boost_ROOT`变量指定Boost库安装目录（即2.2节中安装命令`--prefix`选项指定的目录）。如果是使用系统包管理器安装的（2.1节），Boost库将位于系统标准路径（/usr/include和/usr/lib），因此无需指定该变量，删除上面第一条命令的`-D`选项即可。

生成的可执行程序`example`位于build目录中，下面是一个运行示例：

```shell
$ echo 1 2 3 | ./example
3 6 9 
```

注：在旧版本的CMake中，`find_package(Boost)`命令会使用[FindBoost](https://cmake.org/cmake/help/latest/module/FindBoost.html)模块来查找Boost库。从CMake 3.30起，如果[CMP0167](https://cmake.org/cmake/help/latest/policy/CMP0167.html)被设置为`NEW`，会改为查找上游的[BoostConfig.cmake](https://github.com/boostorg/boost_install/blob/develop/BoostConfig.cmake)文件（Boost 1.70+提供，位于安装目录中的lib/cmake/Boost-x.xx.x目录）。

#### 3.1.2 编译库
本节给出一个使用编译库的例子。下面的程序使用[Boost.Filesystem](https://www.boost.org/library/latest/filesystem/)库输出给定文件的大小：

```cpp
#include <iostream>

#include <boost/filesystem.hpp>

using namespace boost::filesystem;

int main(int argc, char* argv[]) {
    if (argc < 2) {
        std::cout << "Usage: " << argv[0] << " path\n";
        return 1;
    }
    std::cout << argv[1] << ' ' << file_size(argv[1]) << '\n';
}
```

CMakeLists.txt文件如下：

```cmake
cmake_minimum_required(VERSION 3.15)
project(Cpp)

set(CMAKE_CXX_STANDARD 17)

find_package(Boost REQUIRED COMPONENTS filesystem)

add_executable(example example.cpp)
target_link_libraries(example Boost::filesystem)
```

由于Boost.Filesystem是一个编译库，需要在`find_package`命令中通过关键字`COMPONENTS`显式声明`filesystem`，并且链接对应的目标`Boost::filesystem`（相当于链接到库文件libboost_filesystem.a或.so）。

编译命令和上一节的示例相同。下面是一个运行示例：

```shell
$ ./example example
example 44296
$ ls -l example
-rwxrwxr-x 1 zzy zzy 44296 Dec 26 10:24 example
```

注：CMake会自动检测并满足Boost库之间的隐式依赖（例如`Boost::filesystem`依赖`Boost::system`），因此不必指定其下游依赖。参见CMake [FindBoost](https://cmake.org/cmake/help/latest/module/FindBoost.html)模块的说明：

> Implicit dependencies such as `Boost::filesystem` requiring `Boost::system` will be automatically detected and satisfied, even if system is not specified when using `find_package()` and if `Boost::system` is not added to `target_link_libraries()`.

### 3.2 命令行手动编译
如果在命令行手动编译，需要指定Boost头文件和库文件目录。

#### 3.2.1 仅头文件库
使用仅头文件库时，只需将Boost头文件目录（安装目录中的include）添加到编译器的头文件搜索路径。

以3.1.1节的程序为例，在保存example.cpp的目录中执行以下命令。

GCC：

```shell
g++ -I /path/to/boost/include -o example example.cpp
```

MSVC：

```shell
cl /I C:\path\to\boost\include example.cpp
```

如果使用包管理器安装则无需指定`-I`选项，因为/usr/include在编译器默认搜索路径中。

#### 3.2.2 编译库
使用编译库时，除了头文件目录，还需要将库文件目录（安装目录中的lib）添加到编译器的库文件搜索路径，并指定要链接的库名（包括其下游依赖）。

以3.1.2节的程序为例，编译命令如下。

GCC：

```shell
g++ -I /path/to/boost/include -L /path/to/boost/lib -o example example.cpp -lboost_filesystem -lboost_system
```

如果使用包管理器安装则无需指定`-I`和`-L`选项。由于`filesystem`依赖`system`，因此两个库都要链接。如果Boost是动态链接库且不在系统默认路径，运行程序时还需要设置环境变量`LD_LIBRARY_PATH`：

```shell
export LD_LIBRARY_PATH=/path/to/boost/lib:$LD_LIBRARY_PATH
./example
```

MSCV：

```shell
cl /I C:\path\to\boost\include example.cpp /link C:\path\to\boost\lib\libboost_filesystem-vc143-mt-gd-x64-1_93.lib
```

### 3.3 小结
在项目中使用Boost库包括查找和链接两个步骤。

（1）查找

| 安装方式 | CMake | 手动编译 |
| --- | --- | --- |
| 包管理器 | `find_package(Boost)` | 无需额外选项 |
| 源代码 | `find_package(Boost)` + 设置`Boost_ROOT` | `-I /path/to/boost/include`<br>`-L /path/to/boost/lib` |

（2）链接

| 库类型 | CMake | 手动编译 |
| --- | --- | --- |
| 仅头文件库 | 依赖`Boost::boost` | 无需链接 |
| 编译库 | `find_package(Boost COMPONENTS xxx)`<br>+ 依赖`Boost::xxx` | `-lxxx`（包括下游依赖） |

## 参考
* [windows安装编译boost库并使用cmake构建项目](https://zhuanlan.zhihu.com/p/9915168366)
* [Ubuntu/Linux系统编译安装boost库](https://zhuanlan.zhihu.com/p/539122040)
