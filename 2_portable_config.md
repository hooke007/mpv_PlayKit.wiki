# 主设置文件夹（便携式）

_点击段标题右侧的emoji可跳转到对应的文件夹_

### 主设置目录 [🔗](https://github.com/hooke007/MPV_lazy/tree/main/portable_config)

> **mpv-lazy/portable_config**  
> **这是win环境下使用mpv的最高优先级设置文件夹**

当存在 `portable_config` 文件夹时， **mpv.exe** 不会读取 `%AppData%/mpv` 内的文件

**Q** 为什么不用 `%AppData%/mpv` （常规的设置文件夹）  
**A** 我不喜欢

**Q** 如果使用 `%AppData%/mpv` 子目录结构有无变化  
**A** 没有

| 文件名 | 说明 |
| --- | --- |
| mpv.conf | 主要设置文件（官方指定） |
| input.conf | 主要快捷键绑定文件（官方指定） |
| | |
| input_uosc.conf | 取代 input.conf （我的个人指定） |
| profiles.conf | 追加设置文件（非必要、我的个人指定） |
| fonts.conf | FONTCONFIG（非必要、官方指定） |
| script-opts.conf | 管理脚本选项（非必要、我的个人指定） |

追加关联文档：
- [《窗口系列参数 补充内容》](https://github.com/hooke007/MPV_lazy/discussions/69)
- [《profiles 补充内容》](https://github.com/hooke007/MPV_lazy/discussions/42)
- [《实用向的滤镜》](https://github.com/hooke007/MPV_lazy/discussions/120)

#### 快捷键管理

当前 mpv-lazy 版本不使用官方指定的快捷键绑定文件（ input.conf ）。此对象可由用户根据选项 [`--input-conf`](https://mpv.io/manual/master/#options-input-conf) 自定义。  
不使用原始设定的理由是：第三方脚本扩展了原始的 input 语法，使用额外的文件以示区分。

#### FONTCONFIG

[`--sub-font-provider=fontconfig`](https://mpv.io/manual/master/#options-sub-font-provider)  
fontconfig在win的体验比较糟糕不如原生的DirectWrite，不推荐使用。  
编辑修改内容 `<dir>CUSTOMFONTDIR</dir>` 此处的“自定义文件夹”替换为你的字体文件夹（例如： `<dir>C:/player/fonts</dir>` ）  

#### 使用主设置文件管理脚本选项

阅读 [《集中化管理mpv的脚本选项》](https://github.com/hooke007/MPV_lazy/discussions/126) 了解详情

***

### 临时字体路径

> **mpv-lazy/portable_config/fonts**  
> **该文件夹下存放伴随mpv启动，临时装载到内存中的字体**

此路径为默认的临时字体加载路径。你可以用 [--osd-fonts-dir](https://mpv.io/manual/master/#options-osd-fonts-dir) 与 [--sub-fonts-dir](https://mpv.io/manual/master/#options-sub-fonts-dir) 指定到自定义目录。前者参数仅用于OSD，后者仅用于字幕。

开源字体指路：[Google_Fonts](https://fonts.google.com/) & [Github](https://github.com/topics/font)

如果你有海量字体，为了避免浪费内存，推荐使用 **[SubtitleFontHelper](https://github.com/Apache553/SubtitleFontHelper)** 或 **[FontLoaderSub](https://github.com/yzwduck/FontLoaderSub)** 或字体管理类软件实现（半）自动按需加载字体。

***

### 外置脚本路径 [🔗](https://github.com/hooke007/MPV_lazy/tree/main/portable_config/scripts)

> **mpv-lazy/portable_config/scripts**  
> **该文件夹下存放伴随mpv自启动的脚本**

| 脚本名 | 功能 | 说明 | 备注 |
| --- | --- | --- | --- |
| contextmenu_gui（组） | 图形化右键菜单 | [#60](https://github.com/hooke007/MPV_lazy/discussions/60) | 部分功能重合 uosc |
| uosc（组） | OSC界面 多功能版 | [#186](https://github.com/hooke007/MPV_lazy/discussions/186) | 完全冲突 osc_plus<br>部分功能重合 input_plus ; load_plus ; playlist_osd ; contextmenu_gui ; osc{内部脚本} |
| |
| auto_load_fonts.js | fontconfig | [#189](https://github.com/hooke007/MPV_lazy/discussions/189) |
| |
| auto_sub_fonts_dir.lua | 动态切换字幕字体目录 | _脚本内_ | 功能重合 auto_load_fonts |
| input_plus.lua | 快捷指令增强 | _脚本内_ | 部分功能重合 uosc |
| load_plus.lua | 自动补充播放列表<br>快捷载入文件/网址<br>高级次字幕 | [#106](https://github.com/hooke007/MPV_lazy/discussions/106) | 部分功能重合 uosc |
| osc_plus.lua | OSC界面 增强版 | [#18](https://github.com/hooke007/MPV_lazy/discussions/18) | 完全冲突 uosc ; osc{内部脚本} |
| playlist_osd.lua | 高级OSD播放列表 | _脚本内及设置文件_ | 部分功能重合 uosc |
| save_global_props.lua | 保存并恢复属性值 | _脚本内及设置文件_ |
| stats_plus.lua | 统计数据增强 | _脚本内_ | 完全冲突 stats{内部脚本} |
| thumbfast.lua | 缩略图引擎（新版） | _脚本内及设置文件_ |

所有脚本均无预绑定的静态键位，查看 [input.conf](https://github.com/hooke007/MPV_lazy/blob/main/portable_config/input.conf)  的"LUA脚本"部分示例参考  
playlist_osd.lua存在动态绑定键位，查看对应配置文件 [playlist_osd.conf](https://github.com/hooke007/MPV_lazy/blob/main/portable_config/script-opts/playlist_osd.conf) 的相关部分

除了以下特例，大部分脚本皆可独立使用：  
- **thumbfast** 必须依附其中一个 **OSC界面** 使用  

***

### 脚本的设置文件路径 [🔗](https://github.com/hooke007/MPV_lazy/tree/main/portable_config/script-opts)

> **mpv-lazy/portable_config/script-opts**  
> **该文件夹下存放对应mpv脚本的脚本设置文件**

如果“**使用主设置文件管理脚本选项**”，则该文件夹中脚本设置的同名选项会被前者覆盖！！！

通常脚本设置文件名与所属脚本文件同名，实际遵脚本开发者设定为准。  
脚本设置文件切勿美化格式（例如加入无意义的空格）；切勿在参数后注释（应单独另起一行写注释）；  
脚本及其设置文件可能不支持windows的CRLF换行（尝试更改为LF）。  
以上所述情况在自行修改的过程中都可能导致脚本设置文件（部分）失效。

以下为mpv内置脚本所使用的设置文件：
```
console.conf
osc.conf
stats.conf
ytdl_hook.conf
```
_为什么不在 mpv.conf 中用官方的mpv参数 `--script-opts=key1=value1,key2=value2,...`  
不嫌烦和乱的话完全没有问题，只有在脚本所需更改的选项数量极少的情况下，我才会使用。  
[#options-script-opts](https://mpv.io/manual/master/#options-script-opts)_

演示：[《集中化管理mpv的脚本选项》](https://github.com/hooke007/MPV_lazy/discussions/126)

***

### 着色器路径 [🔗](https://github.com/hooke007/MPV_lazy/tree/main/portable_config/shaders)

> **mpv-lazy/portable_config/shaders**  
> **该文件夹下存放第三方着色器**  
> 该目录并非官方指定，只是我的个人习惯，无需遵守。

个别着色器略作修改，与上游存在细微差异  
详细的中文介绍：[《mpv-lazy 第三方着色器》](https://hooke007.github.io/unofficial/mpv_shaders.html)

***

### VS脚本路径 [🔗](https://github.com/hooke007/MPV_lazy/tree/main/portable_config/vs)

> **mpv-lazy/portable_config/vs**  
> **该文件夹下存放Vapoursynth脚本**  
> 该目录并非官方指定，只是我的个人习惯，无需遵守。

打开脚本文件查看并编辑 “**用户选项**” 的参数以适配机器。

**🔺[K7sfunc](https://github.com/hooke007/MPV_lazy/blob/main/k7sfunc.py) 是下列脚本的共用依赖！！！**
| vpy脚本 | 应用场景 | 所需依赖 |
| --- | --- | --- |
| acnet_2x | 经典的anime4k09和ACNet算法 | [Anime4KCPP](https://vsdb.top/plugins/anime4kcpp) |
| bm3d_cuda | 位于最好的降噪算法梯队，复杂且高开销 | [BM3DCUDA_RTC](https://vsdb.top/plugins/bm3dcuda_rtc) |
| ccd_std | 降低彩噪 | [akarin](https://vsdb.top/plugins/akarin) |
| deint_std | 去隔行扫描//反交错 | [znedi3](https://vsdb.top/plugins/znedi3) [NNEDI3CL](https://vsdb.top/plugins/nnedi3cl)<br>[TDeintMod](https://vsdb.top/plugins/tdm) [Yadifmod](https://vsdb.top/plugins/yadifmod) [Bwdif](https://vsdb.top/plugins/bwdif) |
| eedi2_aa_cuda | 抗锯齿 | [EEDI2CUDA](https://github.com/ruihe774/VapourSynth-EEDI2CUDA) |
| f3kdb_std | 去色带 | [Neo_f3kdb](https://vsdb.top/plugins/neo_f3kdb) |
| fft3d_std | 降噪 | [libfftw3f-3.dll](http://fftw.org/install/windows.html)<br>[FFT3DFilter](https://vsdb.top/plugins/fft3dfilter) [Neo_FFT3D](https://vsdb.top/plugins/neo_fft3d) |
| ivtc_std | 修改帧率 | [TIVTC](https://vsdb.top/plugins/tivtc) [VIVTC](https://vsdb.top/plugins/vivtc) |
| mvtools_2x<br>mvtools_std<br>mvtools_Pot | 运动补偿//补帧 | [MVTools](https://vsdb.top/plugins/mv) |
| nlmeans_std | 保护边缘的非局部平均降噪 | [RemoveGrain](https://vsdb.top/plugins/rgvs)<br>[KNLMeansCL](https://vsdb.top/plugins/knlm) [vs-nlm-ispc](https://github.com/AmusementClub/vs-nlm-ispc) |
| nlmeans_cuda | 保护边缘的非局部平均降噪 | [RemoveGrain](https://vsdb.top/plugins/rgvs)<br>[vs-nlm-cuda](https://github.com/AmusementClub/vs-nlm-cuda) |
| nnedi3_2x | 放大 | [mvsfunc](https://vsdb.top/plugins/mvsfunc) [nnedi3_resample](https://vsdb.top/plugins/nnedi3_resample)<br>[fmtconv](https://vsdb.top/plugins/fmtc)<br>[znedi3](https://vsdb.top/plugins/znedi3) [NNEDI3CL](https://vsdb.top/plugins/nnedi3cl) |
| realcugan_cuda | 放大//降噪（开销超级大） | [vsmlrt](https://github.com/AmusementClub/vs-mlrt) |
| realesrgan_cuda | 放大//降噪（开销极大） | [fmtconv](https://vsdb.top/plugins/fmtc)<br>[vsmlrt](https://github.com/AmusementClub/vs-mlrt) |
| rife_2x<br>rife_std | 运动补偿//补帧（效果好但开销很大） | [Miscellaneous_Filters](https://vsdb.top/plugins/misc) [MVTools](https://vsdb.top/plugins/mv)<br>[RIFE](https://vsdb.top/plugins/rife)<br>[VMAF](https://vsdb.top/plugins/vmaf) |
| rife_cuda | 运动补偿//补帧（效果好但开销较大） | [Miscellaneous_Filters](https://vsdb.top/plugins/misc) [MVTools](https://vsdb.top/plugins/mv)<br>[vsmlrt](https://github.com/AmusementClub/vs-mlrt) |
| stab_high | 镜头防抖 | [Miscellaneous_Filters](https://vsdb.top/plugins/misc)<br>[MVTools](https://vsdb.top/plugins/mv)<br>[RemoveGrain](https://vsdb.top/plugins/rgvs) |
| stab_std_obs | 镜头防抖 | [Miscellaneous_Filters](https://vsdb.top/plugins/misc)<br>[MVTools](https://vsdb.top/plugins/mv)<br>[RemoveGrain](https://vsdb.top/plugins/rgvs)<br>[TemporalSoften2](https://vsdb.top/plugins/focus2) |
| svpflow_2x<br>svpflow_std<br>svpflow_Starlight | 运动补偿//补帧 | [SVPflow](https://vsdb.top/plugins/svp1) [SVPflow](https://vsdb.top/plugins/svp2) |
| waifu2x_cuda | 放大//降噪（开销非常大） | [fmtconv](https://vsdb.top/plugins/fmtc)<br>[vsmlrt](https://github.com/AmusementClub/vs-mlrt) |

追加关联文档：
- [《在mpv中使用VapourSynth滤镜》](https://github.com/hooke007/MPV_lazy/discussions/66)
- [《使用svp补帧相关》](https://github.com/hooke007/MPV_lazy/discussions/114)

***

### 调色与色彩特征文件路径 [🔗](https://github.com/hooke007/MPV_lazy/tree/main/portable_config/luts)

> **mpv-lazy/portable_config/luts**  
> **该文件夹下存放luts文件**  
> 该目录并非官方指定，只是我的个人习惯，无需遵守。

_扩展名为cube结尾的是调色预设文件，icc/icm结尾的是色彩特性描述文件。_

| 文件 | 说明 |
| --- | --- |
| FGCine* (8) | FILTERGRADE的免费电影感色调包 |
| pinkgirl | Krell-粉嫩少女-17 |
| | |
| | |
| ACESCG_Linear | ACES CG Linear (Academy Color Encoding System AP1) |
| AdobeRGB1998 | Adobe RGB (1998) |
| DCI(P3)_RGB | SMPTE RP 431-2-2007 DCI (P3) |
| Display_P3 | Display P3 |
| Generic_RGB | 普通RGB |
| ITU_709 | Rec. ITU-R BT.709-5 |
| ITU_2020 | Rec. ITU-R BT.2020-1 |
| ROMM_RGB | ROMM RGB: ISO 22028-2:2013 |
| sRGB | sRGB IEC61966-2.1 |

涉及的mpv选项  
[`--icc-profile=<file>`](https://mpv.io/manual/master/#options-icc-profile)  
[`--lut=<file>`](https://mpv.io/manual/master/#options-lut)  
[`--image-lut=<file>`](https://mpv.io/manual/master/#options-image-lut)  
[`--target-lut=<file>`](https://mpv.io/manual/master/#options-target-lut)  
`--vf=lut3d=file=<file>`

***

### 缓存汇总目录 [🔗](https://github.com/hooke007/MPV_lazy/tree/main/portable_config/_cache)

> **mpv-lazy/portable_config/_cache**  
> **该文件夹下汇总各类缓存文件**  
> 该目录并非官方指定，只是我的个人习惯，无需遵守。

涉及的mpv选项  
[`--icc-cache-dir=<dirname>`](https://mpv.io/manual/master/#options-icc-cache-dir)  
[`--gpu-shader-cache-dir=<dirname>`](https://mpv.io/manual/master/#options-gpu-shader-cache-dir)  
[`--watch-later-directory=<path>`](https://mpv.io/manual/master/#options-watch-later-directory)

注意：如不设定 `--watch-later-directory=<path>` ，将默认使用官方指定路径 `~~/watch_later/`

涉及的脚本  
save_global_props.lua
