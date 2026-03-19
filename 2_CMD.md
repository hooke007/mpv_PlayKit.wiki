# 指令交互

>[!Important]
>>旧版文档 [<s>《快捷键自定义与控制台》</s>](https://hooke007.github.io/unofficial/mpv_input.html) 的部分内容已过时/存在错误。如有冲突的描述，以下文为准。

mpv有个强大的内置脚本，在旧版本中是个叫做console的单脚本，在0.40.0版本中已被拆解成了三个脚本共同完成旧版的console的职能。  
（讲述历史不是这篇的主题，为了简化理解，下文的“控制台”或"console"都是指代这群脚本的功能）

<img height=200 src=https://github.com/user-attachments/assets/9638eef1-4283-4846-b50a-56bf06e35566>

在默认配置下，快捷键 <kbd>`</kbd> 打开控制台， <kbd>ENTER</kbd> 执行你所输入的命令， <kbd>ESC</kbd> 关闭控制台，在控制台打开的时候，其它的可用按键可参考mpv手册的章节[《free-form-text-mode-keybindings》](https://mpv.io/manual/master/#free-form-text-mode-keybindings)。   

而常规的设定快捷键所用的配置文件 `input.conf` 也是以发送命令给mpv的方式进行交互，只不过按键绑定语法的最前端多出一个绑定按键的部分。  
即 input.conf 的语法就是命令语法，会写命令就会用控制台，就会写快捷键方案，反之亦如是。  
```ini
#语法： 键位 --- 【命令】 --- （可选的）注释说明
       <KEY>   Commands   # Comments
#示例：
       Ctrl+q   cycle fullscreen   # 循环切换全屏
```
按键的写法有点小讲究，mpv手册里记录在章节[《input-conf-syntax》](https://mpv.io/manual/master/#input-conf-syntax)，或者快速查看仓库的按键名示例 [input.conf](https://github.com/hooke007/mpv_PlayKit/blob/main/portable_config/input.conf)。

>[!Caution]
>此篇只讲述mpv标准语法以简化理解，个别第三方脚本会扩展 `input.conf` 的语法来满足脚本功能上的实现需求。

## 【命令】

mpv手册中所记录的大部分命令在章节[《list-of-input-commands》](https://mpv.io/manual/master/#list-of-input-commands)，或者快速查看仓库的常用简易命令示例 [input_easy.conf](https://github.com/hooke007/mpv_PlayKit/blob/main/portable_config/input_easy.conf)。下面也挑选了几类有代表性的命令做讲解。

### 1. 选项与属性

写在 `mpv.conf` 里每一行参数的前半部分都是选项（`=`号后半部分是选项的值），大多数选项都有对应的一个同名属性，可让你在mpv运行时通过变更属性的值来达到“临时修改选项的效果”。（当然，不是所有的属性都支持在运行时变更值，常见的大部分都支持，因此此篇跳过特例的讲述。）

在前文提到的《list-of-input-commands》下属小节[《property-manipulation》](https://mpv.io/manual/master/#property-manipulation) 中有进一步的解释。这里只举些简易示例便于理解：
```ini
# “设置” “音量” “90”
set volume 90

# “循环值” “硬解模式” “yes⬅️➡️no”
cycle-values hwdec yes no
```

### 2. 用户脚本的命令

mpv的Lua脚本提供了两个接口 —— [脚本绑定](https://mpv.io/manual/master/#command-interface-script-binding)与[脚本消息](https://mpv.io/manual/master/#command-interface-script-message[-]]])，脚本开发者可通过这两个接口实现自定义的扩展命令。以下为简易示例：
```ini
## https://github.com/hooke007/mpv_PlayKit/blob/main/portable_config/scripts/stats.lua 的统计数据开关
script-binding stats/display-stats-toggle
script-binding display-stats-toggle

## https://github.com/hooke007/mpv_PlayKit/blob/main/portable_config/scripts/stats.lua 的统计数据开关
script-message-to stats display-stats-toggle
script-message display-stats-toggle
```
不管是binding还是message的方式，通常都建议使用带有脚本名的完整形式的命令。  
如果不使用这种方式，当你发送binding或message的时候，它会传递给每个脚本来尝试这个参数，这可能会产生意外的结果（如果不同脚本内存在同名的脚本函数，都会被你这个指令触发）。

### 3. 滤镜的命令

视频滤镜 `vf` 本身作为一个属性，你当然可以用比如 `set vf vflip,hflip` 的基本命令在运行时更改完整的滤镜链。  
不过它也存在同名的特殊命令，允许你以更灵活，更精细的方式调节。以下为简易示例：
```ini
## 覆盖之前的滤镜链为你所指定的新的滤镜链；这种更改整个滤镜链的方式和上文提到的 `set vf xxx` 等效
vf set format=fmt=yuv420p,rotate=angle=90

## 保留之前的滤镜链，在末尾追加你所指定的新的单个滤镜
vf append pad=aspect=3/2

## 检查当前的滤镜链来匹配你当前指定的单个滤镜，如果存在就移除，如果不存在就在末尾追加
vf toggle fps=fps=60

## 清除整个滤镜链；这和前文提到的 `vf set ""` 的方式是等效的
vf clr ""
```
除了常用的 `set` `append` `toggle` 外，还有更多的操作符类型可参考[《object-settings-list-options》](https://mpv.io/manual/master/#object-settings-list-options)

>以上示例中涉及的滤镜的作用可查阅[《实用向的滤镜》](https://github.com/hooke007/mpv_PlayKit/discussions/120)

_更完整的使用记录见mpv手册中的章节[《filter-commands》](https://mpv.io/manual/master/#filter-commands)。_

### 4. 着色器的命令

准确而言，着色器没有特殊命令（因为 [`change-list`](https://mpv.io/manual/master/#command-interface-change-list) 也适用于其它的 **值为列表类的属性** ），但是着色器作为mpv中的一个社区大热门，非常适合拿来举例。

>你在写mpv.conf的选项的时候可能会发现，同一个选项不能写两次（mpv加载时，写在后边的选项会覆盖前面的重名的选项）。  
>而着色器的选项不同，你可以用多行 `--glsl-shaders-append=xxx` 来构建你的自定义的着色器组在启动时预载 —— 此处简化理解就是，能用 `-append` 后缀的选项就是前面提到的
**值为列表类的属性**

在运行时变更着色器组合，参见以下的简易示例：
```ini
## 覆盖之前的着色器组合为你所指定的新的着色器组合；这种方式等效于 `set glsl-shaders xxx`
change-list glsl-shaders set "~~/shaders/AMD_FSR_EASU_rgb_RT.glsl;~~/shaders/adaptive_sharpen_RT.glsl"

## 保留之前的着色器组合，在末尾追加你所指定的新的单个着色器
change-list glsl-shaders append "~~/shaders/Anime4K_Restore_CNN_L.glsl"

## 检查当前的着色器组合来匹配你当前指定的单个着色器，如果存在就移除，如果不存在就在末尾追加
change-list glsl-shaders toggle "~~/shaders/plane_block_RT.glsl"
```
除了常用的 `set` `append` `toggle` 外，还有更多的操作符类型可参考[《string-list-and-path-list-options》](https://mpv.io/manual/master/#string-list-and-path-list-options)  
其中涉及指定多个项目的情况，不同着色器路径之间的分隔符取决于系统（Windows为`;`，unix为`:`），使用的符号不匹配系统会导致无法正常读取着色器文件。

>以上示例中涉及的着色器的作用可查阅[GLSL](https://github.com/hooke007/mpv_PlayKit/wiki/4_GLSL)

