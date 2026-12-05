---
title: "配置 C++20 Modules 项目"
summary: "使用 CMake 作为构建系统，编译 C++20 Modules 程序，并在 VSCode 和 CLion 中配置代码高亮。"
date: "2026-12-05"
---

## 编译

### 环境

- 系统：Debian testing (forky)
- CMake v4.5.1
- GCC v16.2.0

除了`gcc-16`，没有用到其他 APT 包，所以理论上 Windows 和 MacOS 也能用。

### Header unit

我在 cppreference.com 的 [Modules (since C++20)](https://en.cppreference.com/cpp/language/modules) 页面看到类似的代码：

```cpp
import <print>;
// ...
```

编译时报错：

```text
In module imported at /home/tanky/cmake-cxx-module/test.cpp:1:1:
/usr/include/c++/16/print: error: failed to read compiled module: No such file or directory
/usr/include/c++/16/print: note: compiled module file is ‘gcm.cache/./usr/include/c++/16/print.gcm’
/usr/include/c++/16/print: note: imports must be built before being imported
/usr/include/c++/16/print: fatal error: returning to the gate for a mechanical issue
```

后来我知道，这种写法叫 Header unit ，CMake 不支持。

那就只剩两条路，要么继续用`#include`，要么用`import std`。既然都用 C++ modules 了，那肯定要避免`#include`，所以就只剩下`import std`。

根据 [cmake-cxxmodules(7)](https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html) 文档，CMake 从 v4.5 开始才支持`import std`。

### 安装 CMake

Debian testing 的 APT 仓库中，最新版本是 v4.3.4 ，所以我只能手动安装最新版本。

去 CMake 在 GitHub 上的 [Releases](https://github.com/Kitware/CMake/releases) 里下载最新版本，目前是 v4.5.1 ，我下载了`cmake-4.5.1-linux-x86_64.tar.gz`。

解压：

```shell
tar -xf cmake-4.5.1-linux-x86_64.tar.gz
```

然后在`~/.bashrc`中设置`PATH`环境变量。

顺便把系统 CMake 卸载了：`sudo apt remove cmake`。

### 代码

`test.cpp`:

```cpp
import std;

int main() {
    std::print("Hello world!");
    return 0;
}
```

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 4.5)
project(test_cppm)

add_executable(test test.cpp)
set_property(TARGET test PROPERTY CXX_STANDARD 26)
```

[CMP0155](https://cmake.org/cmake/help/latest/policy/CMP0155.html) 策略需要`cmake_minimum_required()`在`3.28`或以上，否则 CMake 不会扫描模块依赖，编译时会有类似这样的报错：

```text
/home/tanky/cmake-cxx-module/test.cpp:1:1: error: ‘import’ does not name a type
    1 | import std;
      | ^~~~~~
/home/tanky/cmake-cxx-module/test.cpp:1:1: note: C++20 ‘import’ only available with ‘-fmodules’, which is not yet enabled with ‘-std=c++20’
```

## 代码高亮

### VSCode

我用的是 [VSCodium](https://github.com/VSCodium/vscodium) ，和官方 VSCode 相比，它去掉了 telemetry ，其他完全相同。版本是 v1.143 。

让 CMake 在 build 目录中生成`compile_commands.json`：

```shell
cmake -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=1
```

我之前用 APT 安装了`clangd-22`包，并在 VSCodium 里安装了 [clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd) 插件，但是它会报错。

找到了 clangd 的 [issue #1293](https://github.com/clangd/clangd/issues/1293) ，开发者说 clangd 的 C++20 modules 支持还在开发中，底下有一条评论，说 [clice](https://github.com/clice-io/clice) 支持 C++20 modules 。

在 GitHub 上看 clice 的 tags ，第一个 tag (v0.1) 是在一个月前，相当新的工具。看到 contributors 排名第二是 Claude ，也不知道质量如何。不管怎样，试试再说。

在 VSCodium 中安装 [clice](https://marketplace.visualstudio.com/items?itemName=clice-io.clice) 插件，它自带 clice 的 binary ，不需要另外安装。

![VSCodium clice](./img/vscodium-clice.webp)

效果还不错。

### CLion

不管是 clangd 还是 clice ，它们的高亮做得不错，但补全做得一般般。CLion 的补全做得挺好，而且 UI 好看一些。

我用的 CLion 版本是 2026.3.0.3 。

打开 Settings > Build, Execution, Deployment > Toolchain ，这个版本的 CLion 自带的 CMake 是 4.4.2 ，还不支持`import std`，手动设置 CMake 的路径为刚才安装的 CMake 所在的路径。

重新加载 CMake 项目后：

![CLion (gcc)](./img/clion-gcc.webp)

于是，我找到了 JetBrains YouTrack 里的 issue [CPP-39623](https://youtrack.jetbrains.com/issue/CPP-39632/import-std-CLion-cant-resolve-module-std-in-case-of-clang) ，看到他们用的都是 clang 编译器，那我也安装 clang 试试：

```shell
sudo apt install clang-23
```

然后在 CLion 的设置中，把工具链里的 C++ compiler 改成`clang++-23`，重新加载 CMake 项目，正常工作。

![CLion (clang)](./img/clion-clang.webp)

## 总结

2026 年 12 月，C++ modules 好用了吗？好用。

就像上面给出的代码。
在 C++ 代码中，只需要一行`import std`。
在 CMakeLists 中，只需要多一行代码，把 C++ 标准设置在 23 以上。

如果需要 module interface ，也仅仅是在 CMakeLists.txt 中加上一行：

```cmake
target_sources(my_target PUBLIC FILE_SET my_interface TYPE CXX_MODULES FILES test.cppm)
```

（它还可以把`target_include_directories()`替换掉，所以连多一行都不用）

但是，我们距离广泛使用支持 C++ modules 的库，还有很远。

先不说其他构建系统，CMake 需要 v4.5 以上才支持`import std`，而 v4.5.0 在三周前才发布。除此之外，GCC 需要在 v15 或以上，在 macOS 上，GCC 需要在 v16 或以上。

可能要等很久，这些软件才会进入开发者的电脑，以及 CI 环境。

目前，支持 C++ modules 的库，绝大多数都是 header 的 wrapper ，我们距离 modules native ，也就是完全不使用 header ，还有很长的路要走。

