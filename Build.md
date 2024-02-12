## How to build this project (Chinese)

### 1. 环境要求

虽然说本人是“优化至上”派，将极致优化奉为首位，但是为了适应本人的主力开发机，在搭建开发环境时请遵循以下环境要求：

* CPU：支持AVX指令集的x64CPU
* GPU：至少支持Vulkan 1.3.216版本以及OpenGL4.6版本的GPU
* OS：64位OS（Windows10、11，Ubuntu 22.04）
* C++编译器：支持C++ 14标准

其中，由于引擎源码目前只在Ubuntu平台上编译通过并顺利运行，所以只写明了Ubuntu，其它发行版Linux暂未尝试编译，如有什么需要支持的新的Linux发行版，欢迎issue提出。同时以上标准在之后还会更新以及细化，造成的不便还请谅解。

### 2. 安装依赖

本项目使用[xmake](https://xmake.io/#/)构建工具进行构建，安装步骤以及基础使用方法可以移步至xmake官网查看，安装完成后，在终端命令行中键入如下指令：

```bash
$ xmake -h
```

出现如下结果表示可以进行接下来的步骤：
![xmake 安装成功](https://github.com/HuajiKojima/ShadowPlayEngine2/assets/44185970/b73a573b-7853-4cd2-b917-23fede3c2a6d)

由于本项目中有使用到Vulkan API，所以接下来需要安装Vulkan SDK，Vulkan SDK的安装可以参考[这个](https://vulkan-tutorial.com/Development_environment)。但是只用安装SDK即可，GLFW以及GLM等后续配置不用再看，因为```xmake.lua```已经为你配置好GLFW以及GLM的包依赖，就不用那么麻烦了。

在你clone完本项目代码后，进入项目根目录，接下来可以根据你的个人喜好进行项目构建（目前仅有Windows平台的构建，其他平台构建在之后会更新）：

### 3. 使用Visual Studio进行构建 (Windows)：

本项目内已经包含了一键式项目生成的批处理文件```ProjectGenerate.bat```,双击本文件运行，根目录下即可生成“Visual Studio解决方案"（.sln）文件，位于文件夹“vs20xx”处（其中，20xx代表你的VS版本，目前批处理文件以及ignore中仅包含了VS2022，其它版本后续会加入）。

接下来打开解决方案即可开始进行编辑与构建，不过推荐另起一个新分支后再进行项目生成操作。

### 4. 使用VSCode 进行构建(Windows):

在使用VSCode进行开发之前，建议先为你的VSCode安装XMake扩展插件以及微软官方的C/C++扩展插件，安装完成后直接在你的VSCode中“打开文件夹”即可，在初次构建之前，请先在根目录中
运行命令```$ xmake```，确保生成“.xmake”文件夹后再进行开发。

但是，使用VSCode进行编辑时有时会出现无法找到路径或者是无法找到某些定义，确实让人头疼，在“.vscode”文件夹中的```c_cpp_properties.json```的文件中相应部分加入如下语句：

```json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${workspaceFolder}/**",
                "VulkanSDK的include路径",
                "GLFW的include路径",
                "GLM的include路径",
                "glad的include路径",
                "TinyXML2的include路径"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE",
                "SHADOWPLAY_PLAT_WIN",
                "SHADOWPLAY_CORE_EXPORT",
                "SHADOWPLAY_CONFIG_EXPORT",
                "SHADOWPLAY_TOOLS_EXPORT",
                "SHADOWPLAY_DEBUG",
                "SHADOWPLAY_API_VK",
                "SHADOWPLAY_API_DIRECTX"
            ]
        }
    ],
    "version": 4
}
```

这样即可甩掉让人烦恼的红色波浪线了

在以上步骤完成后即可开始进行编辑与编译，同样地，还请创建一个新分支进行你自己的开发。

### 5. 使用VSCode构建（Ubuntu）

一部分的步骤与Windows平台下大致相同，同样推荐为vscode安装xmake插件以及C/C++插件。在安装完vulkan sdk之后请设置PATH以及LD_LIBRARY_PATH环境变量，之后在项目目录下直接打开vscode，点击插件提供的build即可构建。

若在构建过程中提示缺少cmake，请先安装cmake，因为这里的vulkan sdk包导入采用的是cmake的导入方式。

同样的，若vscode在代码中显示红色波浪线，请在include path中添加相关库的include地址，以下给出在Ubuntu环境下各依赖库的include以及lib地址，方便各位在配置时不会出现问题

vulkansdk：
* include路径：```/usr/include```
* bin路径：```/usr/bin```
* lib路径：```/usr/lib/x86_64-linux-gnu```

glfw, glad以及glm：
这几个库的include路径因人而异，但大致路径都在```~/.xmake/packages/g/```之下。



## How to build this project (English)

### 1. Enviroment demand

Here is the environment demand of this project:

* CPU: The x64 CPU and support AVX.
* GPU: Mordern GPU support Vulkan (version 1.3.216 or better) and OpenGL (version 4.6).
* OS: x64 OS (Windows 10 and 11, Ubuntu 22.04).
* Compiler: Support the C++ 14 standard.

### 2. Install the rely

This project use three graphics apis: Vulkan, OpenGL and DirectX to develop, but Vukan SDK is not install on your develop environment by default, you need to install Vulkan SDK on your machine by yourself before build this project. Please visit [here](https://vulkan-tutorial.com/Development_environment) to install vulkan. **(P.S. GLFW, glad, glm and other rely library will be auto install in the xmake build, don`t worry.)**

Next, this project use xmake tool to build. Please visit [here](https://xmake.io/#/) to know how to install xmake and use it. After you install, you can input this command in the bash:

```bash
$ xmake -h
```
If result like this, you can continue the next step:

![xmake Install success](https://github.com/HuajiKojima/ShadowPlayEngine2/assets/44185970/b73a573b-7853-4cd2-b917-23fede3c2a6d)

### 3. Build with Visual Studio on Windows

In the root of this project, "ProjectGenerate.bat" can auto create a sln file in the "VS20XX" folder. (P.S. "XX" is your Visual Studio version.) You can develop and build this project with Visual Studio on Windows now after you double click the sln file, create new branch to develop and build on your machine is recommend.

### 4. Build with VSCode on Windows

Install the "xmake-vscode" and "C/C++ Extensions" to the VSCode before you build is recommend. Open the project folder by bash and input this command: ```$ xmake```, make sure the ```.xmake``` folder is generated in the project root. Then open the folder by VSCode, you can develop and build this project at now.

But, the xmake extension of VSCode don`t provide the project include path to VSCode. If the "Littile red line" makes you annoying, input these content to the "c_cpp_properties.json" can wipe out those line:

 ```json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${workspaceFolder}/**",
                "VulkanSDK include path",
                "GLFW include path",
                "GLM include path",
                "glad include path",
                "TinyXML2 include path"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE",
                "SHADOWPLAY_PLAT_WIN",
                "SHADOWPLAY_CORE_EXPORT",
                "SHADOWPLAY_CONFIG_EXPORT",
                "SHADOWPLAY_TOOLS_EXPORT",
                "SHADOWPLAY_DEBUG",
                "SHADOWPLAY_API_VK",
                "SHADOWPLAY_API_DIRECTX"
            ]
        }
    ],
    "version": 4
}
```

And the path of the rely library (except the Vulkan SDK and DirectX) is the "C:/Users/your account/AppData/Local/.xmake/packages/first parameter of rely name/rely name".

### 5. Build with VSCode on Ubuntu

Same like Windows, If you want build this project on Ubuntu without less problem, xmake and cmake installed is first, the VSCode and extensions are recommend too.  

The path of rely library like this:

vulkansdk：
* include: ```/usr/include```
* bin: ```/usr/bin```
* lib: ```/usr/lib/x86_64-linux-gnu```

glfw, glad, glm and other rely：
```~/.xmake/packages/first parameter of rely name/rely name```

Please input these path and macros to the "c_cpp_properties.json" to wipe out the "Littile Red Line".


 
