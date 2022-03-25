# mpv懒人包 维基

***

### 项目说明

爱折腾的一起交流学习使用技巧  
想省事的直接下载懒人包/简易包

***

### 发版周期

不定。  
主仓库不包含二进制文件、插件等， `git clone` 这个项目并不能完全适用于你的本地mpv  
如果仿照我的习惯整合懒人包，请参照下方的目录树。

***

### 本地文件树结构

这是一个可参考的标准化的组件路径。  
我使用的是 [便携化的设置文件夹](https://mpv.io/manual/master/#files-on-windows)  
_此时在 **mpv.conf** 中 `~~/`引用的相对路径即指向 `.../mpv-lazy/portable_config/`_

如果你使用的是 **常规的设置文件夹** ，只需要把 `/portable_config/` 内的文件转移至 `%APPDATA%/mpv/`
```
/.../
└─ /mpv-lazy/
   │  mpv.exe & mpv.com
   │  mpv-BenchMark.conf
   │  mpv-test.conf
   │  mpv-？？模式.bat
   │
   └─ /portable_config/
      │  input.conf
      │  mpv.conf
      │  profiles.conf
      │  ?????.vpy
      │
      ├─ /scripts/
      │    ?????.lua
      │    /<脚本群组文件夹>/
      │    │  main.lua
      │    └─ <附属文件> 
      │
      ├─ /script-opts/
      │    ?????.conf（名称通常对应脚本名）
      │
      ├─ /shaders/
      │    ?????.glsl
      │    ?????.hook
      └─ /vs/
         └─ ?????.vpy

```
我也使用便携版Python VapourSynth  
即解压所有包内文件到 `mpv.exe` 的同级
```
/.../
└─ /mpv-lazy/
   │  python.exe
   │  VSPipe.exe
   │  VapourSynth.dll
   │  xxxx.py
   │  <等等文件>
   │  
   └─ /vapoursynth64/
      └─ /plugins/
         └─ <这里放置自行添加的vs插件>
```
youtube-dl或YT-DLP和FFmpeg也被我顺手放一起
```
/.../
└─ /mpv-lazy/
   │  ffmpeg.exe
   │  youtube-dl.exe
   └─ yt-dlp.exe
```
tcl/tk依照我的懒人包预设放在此处
```
/.../
└─ /mpv-lazy/
   └─ tclsh.exe
```
安装注册的脚本文件置于 `mpv.exe` 的次级
```
/.../
└─ /mpv-lazy/
   └─ /installer/
      │  mpv-icon.ico
      │  mpv-install.bat
      └─ mpv-uninstall.bat
```