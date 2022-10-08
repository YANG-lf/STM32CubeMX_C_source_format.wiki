## STM32CubeMX_C_source_format wiki!
首先，说明一下写这个文件的初衷——在我的stm32工程使用stm32CubeMX生成makefile文件使用VS Code编译，在移植U8G2图形库，遇到的问题。移植的文件库里.c文件较多，而此时需要手动添加依赖到makefile中就比较繁琐，于是用pytkinter写了这个小exe，输出依赖所需的格式。
## 