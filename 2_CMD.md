# 指令交互

>[!Important]
>>旧版文档 [《快捷键自定义与控制台》](https://hooke007.github.io/unofficial/mpv_input.html) 的部分内容已过时/存在错误。如有冲突的描述，以下文为准。

mpv有个强大的内置脚本，在旧版本中是个叫做console的单脚本，在0.40.0版本中已被拆解成了三个脚本共同完成旧版的console的职能。  
（讲述历史不是这篇的主题，为了简化理解，下文的“控制台”或"console"都是指代这群脚本的功能）

<img height=150 src=https://github.com/user-attachments/assets/9638eef1-4283-4846-b50a-56bf06e35566>

在默认配置下，快捷键 <kbd>`</kbd> 打开控制台， <kbd>ENTER</kbd> 执行你所输入的命令， <kbd>ESC</kbd> 关闭控制台，在控制台打开的时候，其它的可用按键可参考mpv手册的章节[《free-form-text-mode-keybindings》](https://mpv.io/manual/master/#free-form-text-mode-keybindings)。   

而常规的设定快捷键所用的配置文件 `input.conf` 也是以发送命令给mpv的方式进行交互，只不过按键绑定语法的最前端多出一个绑定按键的部分。  
即 input.conf 的语法就是命令语法，会写命令就会用控制台，就会写快捷键方案，反之亦如是。  
```ini
#语法： 键位 --- 【命令】 --- （可选的）注释说明
       <KEY>   Commands   # Comments
#示例：
       Ctrl+q   cycle fullscreen   # 循环切换全屏
```
按键的写法有点小讲究，mpv手册里记录在章节[《input-conf-syntax》](https://mpv.io/manual/master/#input-conf-syntax)，或者快速查看仓库的按键名示例 [input.conf](https://github.com/hooke007/MPV_lazy/blob/main/portable_config/input.conf)。

>[!Caution]
>此篇只讲述mpv标准语法以简化理解，个别第三方脚本会扩展 `input.conf` 的语法来满足脚本功能上的实现需求。

## 【命令】

mpv手册中所记录的大部分命令在章节[《list-of-input-commands》](https://mpv.io/manual/master/#list-of-input-commands)，或者快速查看仓库的常用简易命令示例 [input_easy.conf](https://github.com/hooke007/MPV_lazy/blob/main/portable_config/input_easy.conf)。

### 1. 选项与属性

写在 `mpv.conf` 里每一行参数的前半部分都是选项（`=`号后半部分是选项的值），大多数选项都有对应的一个同名属性，可让你在mpv运行时通过变更属性的值来达到“临时修改选项的效果”。（当然，不是所有的属性都支持在运行时变更值，常见的大部分都支持，因此此篇跳过特例的讲述。）

在前文提到的《list-of-input-commands》下属小节[《property-manipulation》](https://mpv.io/manual/master/#property-manipulation) 中有进一步的解释。这里只举些简易示例便于理解：
```
# “设置” “音量” “90”
set volume 90
# “循环值” “硬解模式” “yes⬅️➡️no”
cycle-values hwdec yes no
```

### 2. 用户脚本的命令

...

### 3. 滤镜的命令

...

### 4. 着色器的命令

...
