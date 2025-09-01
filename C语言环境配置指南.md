一. 工具链安装
1. 下载msys2
2. 运行pacman -Syu 更新系统
3. 运行命令 pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain 安装 64 位 GCC 工具链 （如果需要 32 位，请使用 mingw-w64-ucrt-i686-toolchain）。当终端提示你选择要安装的软件包时，直接按 Enter 键默认全选即可。
4. 将 C:\msys64\ucrt64\bin (或你的安装路径) 添加到系统的 Path 环境变量中并重启计算机
5. 验证安装：完全关闭并重新打开一个终端（CMD, PowerShell 或 VS Code 的终端），输入 gcc --version。如果能看到 GCC 的版本信息，则证明工具链和环境变量已配置成功。

二. vscode环境配置

1. 安装 VS Code 必备扩展
打开 VS Code，在扩展市场搜索并安装 C/C++ Extension Pack。这是微软官方的扩展包，包含了进行 C/C++ 开发所需的一切核心功能：
C/C++: 提供语言支持、智能提示 (IntelliSense)、代码补全和调试功能。
C/C++ Themes: 提供代码高亮主题。
CMake Tools: 如果你使用 CMake 构建系统，这个很有用。

2. 创建你的第一个 C 项目
在电脑上创建一个新的文件夹，例如 C_Projects。
在 C_Projects 里再创建一个项目文件夹，例如 HelloWorld。
使用 VS Code 打开 HelloWorld 这个文件夹 (文件 -> 打开文件夹...)。
在 VS Code 的文件浏览器中，新建一个文件，命名为 hello.c。
在 hello.c 中输入经典的 "Hello, World!" 代码：
```c
#include <stdio.h>

int main() {
    printf("Hello, C World!\n");
    return 0;
}
```

3. 配置 IntelliSense - c_cpp_properties.json

这个文件告诉 VS Code 在哪里找到编译器和系统头文件，以便提供准确的代码补全和错误检查。

按 Ctrl+Shift+P 打开命令面板。输入 C/C++: Edit Configurations (UI) 并回车。这会自动在你的项目文件夹下创建一个 .vscode 文件夹，并打开 c_cpp_properties.json 文件的图形化界面。

你需要确认以下几个关键配置：
配置名称 (Configuration name): 默认为 Win32 即可。
编译器路径 (Compiler path): 点击下拉菜单，VS Code 通常能自动检测到你添加到 PATH 的 GCC。选择类似 C:/msys64/ucrt64/bin/gcc.exe 的路径。
IntelliSense 模式 (IntelliSense mode): 应该会自动设置为 windows-gcc-x64。

修改后的 c_cpp_properties.json 文件内容应该类似这样：
```json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "__UNICODE__"
            ],
            "compilerPath": "C:/msys64/ucrt64/bin/gcc.exe",
            "cStandard": "c17",
            "cppStandard": "gnu++17",
            "intelliSenseMode": "windows-gcc-x64"
        }
    ],
    "version": 4
}
```

4. 配置编译任务 (Build Task) - tasks.json

这个文件告诉 VS Code 如何调用 gcc.exe 来编译你的代码。

确保你当前打开的文件是 hello.c。点击顶部菜单栏的 终端 (Terminal) -> 配置默认生成任务 (Configure Default Build Task)...。在弹出的选择框中，选择 C/C++: gcc.exe build active file。这会自动创建并打开 .vscode/tasks.json 文件。

默认的配置已经能用，但我们可以优化一下，让它更强大（比如加入调试信息）：
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "type": "cppbuild",
            "label": "C/C++: gcc.exe build active file", // 任务的名字
            "command": "C:\\msys64\\ucrt64\\bin\\gcc.exe", // 编译器命令
            "args": [
                "-fdiagnostics-color=always",
                "-g", // <-- 添加 -g 参数以生成调试信息
                "${file}",
                "-o",
                "${fileDirname}\\${fileBasenameNoExtension}.exe" // 输出的可执行文件名
            ],
            "options": {
                "cwd": "${fileDirname}"
            },
            "problemMatcher": [
                "$gcc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "detail": "compiler: C:\\msys64\\ucrt64\\bin\\gcc.exe"
        }
    ]
}
```

5. 配置调试器 (Debugger) - launch.json

这个文件告诉 VS Code 如何启动调试器 (gdb.exe) 来运行和调试你的程序。

切换到 VS Code 左侧的“运行和调试”侧边栏（带虫子和播放按钮的图标）。点击 创建 launch.json 文件 链接。在弹出的选择框中，选择 C++ (GDB/LLDB)。接着，选择 C/C++: gcc.exe build and debug active file。

这会自动创建并打开 .vscode/launch.json 文件。请检查并确保配置如下：
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "C/C++: gcc.exe build and debug active file",
            "type": "cppdbg",
            "request": "launch",
            "program": "${fileDirname}\\${fileBasenameNoExtension}.exe", // 要调试的程序
            "args": [],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "externalConsole": false, // true 会弹出一个独立的黑窗口
            "MIMode": "gdb",
            "miDebuggerPath": "C:\\msys64\\ucrt64\\bin\\gdb.exe", // 调试器的路径
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "C/C++: gcc.exe build active file" // <-- 核心！
        }
    ]
}
```
