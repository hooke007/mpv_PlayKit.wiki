常见问题解答  
ver.20251010

>如无特别说明，以下的每个问答都是基于Windows单平台的情况。

## 单独下载或更新主程序

>真的有人不知道 在哪里下载 `mpv.exe`
>>如果还有选择困难症 —— 那就用第一个

https://mpv.io/installation/

## 懒人包是什么

懒人包即 mpv-lazy ，相当于新手包（这不代表极低的使用门槛），由于mpv的复杂特性它其实也并没法让你做到极致的懒，只能增加初始易用度，略微减少学习成本。使用前务必完整阅读[《新快速说明》](https://github.com/hooke007/mpv_PlayKit/discussions/194)  
如果你想打好mpv的使用基础，那我依然推荐阅读[《win10/11 mpv播放器通用教程》](https://hooke007.github.io/unofficial/mpv_start.html)。  
这个项目的旧名叫 <s>MPV_lazy</s> ，两者并不相同，只是当初起名没想那么多很随意的产物。mpv-lazy 只内置了一部分 mpv_PlayKit 的组件。

## 如何修改设置/快捷键

假如还未阅读过前述的两个说明，这里做个简短概括。  
一般情况下，可修改主设置目录中的 `mpv.conf` 和 `input.conf` 文件。可以参考[《Wiki的portable_config分页》](https://github.com/hooke007/mpv_PlayKit/wiki/2_portable_config)和仓库的目录结构。  
主设置目录在[不同系统上不同](https://mpv.io/manual/master/#files)，本仓库是以Windows的便携式设置为基础。  
主快捷键文件也可以改变，懒人包当前使用的是自定义的 `input_uosc.conf` 文件。

### 如何安装扩展功能

一般情况下，脚本安装到 `scripts` 目录中。其它诸如字体，着色器等也可以参考上述的《Wiki的portable_config分页》。

## 高性能模式

在mpv多次迭代之后，默认设置的性能消耗有了显著提升（特别是对于低端机器）。我的懒人包的预设设置也不是省油的灯。  
如果你没有特殊的需求，仅需在 mpv.conf 中添加以下参数回归旧版本的“高性能模式”（如果已有内容，请将其放置在一般参数的最后行，profile之前，以确保实际生效）
```ini
hwdec = auto
profile = fast
```

#### - 内存读写

如果你的硬盘很慢，可以考虑将本地视频缓存进内存，可以有效改进跳转（特别是帧步退）时的表现。编辑 mpv.conf
```ini
cache = yes
demuxer-max-bytes = 2048MiB
demuxer-max-back-bytes = 1048MiB   # 也可以给个较高的前缓存量防止mpv过于积极的回收已播完的内容（如果你很需要往回跳的话）
```

## 单实例模式

原生不支持。和其它CLI程序一样，几乎没有支持限制单窗口运行的。

>但是有代理实现（注意：`umpv`的实现需要占用`--input-ipc-server`功能，这与其它使用该参数的脚本冲突。）  
>Linux用户：使用官方的 [umpv](https://github.com/mpv-player/mpv/blob/master/TOOLS/umpv)；
>
>Windows用户（懒人包用户直接跳到第二步）：  
>1.下载仓库 `/installer` 目录的 `umpv-install.bat` `umpv-uninstall.bat`（放置到`mpv-install.bat`旁）  
>下载[umpv_onefile](https://github.com/hooke007/dotfiles/releases/tag/mpv_addones)，解压其中的 `umpv.exe` 放置到`mpv.exe`旁  
>下载仓库主目录的 `umpv.conf` 放置到`mpv.exe`旁  
>2.以管理员模式运行`umpv-install.bat`即把此模式设为默认。  
>如需兼容其它也使用`--input-ipc-server`的脚本或程序，可修改`umpv.conf`内的启动参数  

其它方式见关联讨论：[《（伪）单实例模式》](https://github.com/hooke007/mpv_PlayKit/discussions/543)

## 特定单个文件的设置

需要在主设置文件中启用 `--use-filedir-conf=yes` （懒人包已默认启用）。  
这可以处理一些特例文件需要的特殊参数的情况（常规情况下你并不需要），只在播放指定文件时应用，播放其它文件时恢复。

启用前置参数后，建立和目标文件名一致的conf，将其放置在 **源文件旁** 或 mpv.conf 所在目录下。  
>例如你需要仅对 test.mp4 使用参数 `hue=-1` ，那就创建一个叫 test.mp4.conf 的文件（并填入目标参数后保存），放在上述的路径（二选一）。

### - 特定目录的设置

类似于 **“特定单个文件的设置”** 。同样需要 `--use-filedir-conf=yes` （懒人包已默认启用）。  
后续操作的区别是，建立一个额外的 `mpv.conf` 放在目标路径下。  
>例如你需要仅对 `D:\Videos` （不含子文件夹）中的所有视频使用参数 `hue=-1` ，那就在该路径创建一个叫 mpv.conf 的文件（并填入目标参数后保存）。

>[!NOTE]
>**“特定单个文件的设置”** 的优先级要更高。  
>即先应用全局设置（主设置目录的mpv.conf），其次是全局设置内引用的设置文件 `--include` ，然后应用特定目录的设置，最后再应用特定文件的设置。

## 界面操作说明

原版mpv使用内置脚本osc提供的名为bottombar的默认布局。  
<img width=800 src="https://hooke007.github.io/unofficial/_assets/mpv_start-osc.png">
>[!IMPORTANT]
>此界面的元素和对应的操作按钮功能都可能随版本更新而不断变化，以官方说明为准 https://mpv.io/manual/master/#the-interface  

mpv-lazy 当前使用uosc作为第三方的界面，详见 [#186](https://github.com/hooke007/mpv_PlayKit/discussions/186)

## 高分屏的界面元素过小

通常不存在此问题，除非使用了参数 `--hidpi-window-scale=no` （mpv.conf）禁用了mpv的DPI缩放，使用它的原因是属性 `window-scale` 的缩放系数会受dpi的影响而变化，导致用户无法（在stats页面）正确快速判断窗口缩放系数。  
不幸的是部分OSC类脚本通常依赖此属性进行缩放适配。因此你可以重新启用此选项以获得最佳缩放率。  

当前懒人包使用uosc脚本作为界面，其自带的脚本选项 `ui-scale` 额外独立进行缩放控制（编辑 script-opts.conf ）。

## 无法将外部文件或地址拖放到mpv窗口进行播放

不要以管理员模式启动mpv；检查是否设置文件中意外禁用了 [`--drag-and-drop`](https://mpv.io/manual/master/#options-drag-and-drop)

## 快捷键无效

mpv在有些平台支持 IME （多语言布局）  
示例：假如在 input.conf 中你注册了这样的按键方案 ——
```
.   show-text "test"
```
如果你此时正在使用中文输入法的中文模式，你可能会发现按下 <kbd>.</kbd> 无法触发其对应功能，那么有多种处理方式：  
(1)切换到输入法的英文布局或英文模式；  
(2)在 input.conf 中增加中文模式的对应“键位”，即
```
。   show-text "test"
```
(3)在 mpv.conf 中禁用IME功能（这需要高于[7f4add8](https://github.com/mpv-player/mpv/commit/7f4add8ddbab053958f37b4a7a2f27ffc5d20096)版本的mpv）
```
--input-ime=no
```

旧版mpv的用户可以使用一个第三方的临时禁用IME的脚本： [ime.lua](https://gist.github.com/verygoodlee/51a54415b4e77191da97db029aef383d)

## 前后跳转的时间不准确

mpv的初始快捷键 <kbd>左键</kbd><kbd>右键</kbd> 或 原始osc时间轴的拖动操作 默认采用关键帧（I帧）跳转，优势是更快的解码响应。  
通常一个视频中的关键帧数量较为稀有，因此可能会产生自动多次跳转现象以寻找到离目标位置最近的下一个关键帧。以input.conf中的最常见的跳转命令 `seek 5` 为例，当执行此命令时，mpv向前标定到5s的位置，如果发现就近就有关键帧，执行跳转；如果没有，以5s为步进（即距离初始位置10s处）找到关键帧并跳转，如果仍然没有，以前述逻辑类推执行。

#### 调整跳转精细度

- 如果需要的是十分精确的时间跳转，将 `seek 5` 命令替换为 `seek 5 exact` ，代价是较慢的跳转速度，因为非关键帧的解码比关键帧复杂耗时  
- 原始osc的时间轴拖动由[它的脚本选项](https://mpv.io/manual/master/#on-screen-controller-seekbarkeyframes)控制。其它类osc脚本可能也存在该类选项，应询问脚本开发者  
- mpv的全局选项 [--hr-seek=yes](https://mpv.io/manual/master/#options-hr-seek) 也可以作为粗暴的解决方案。（但是如果使用了它，会让原本的 `seek 5` 命令也不再遵循关键帧跳转，也可能破坏其它脚本的设定跳转行为，因此不太推荐使用它。）  
- 如果你的视频关键帧占比较为丰富，降低seek的颗粒度比如 `seek 3` 就可以防止大幅度的时间轴跳跃，同时保持高速的解码。

## VO是什么

可以简单的类比成directshow架构播放器里的“视频渲染器”选项。  
`--vo=gpu`是当下几乎完美的选择，`gpu-next`的定位是继任者但尚未完善。  
gpu-next 新增了很多功能（例如杜比视界的基本播放），一些gpu原有的功能表现也不完全一致，参见 [#39](https://github.com/hooke007/mpv_PlayKit/discussions/39)

>[!IMPORTANT]
>_以下内容除非特别注明，都默认是在描述--vo=gpu下的特性。_

## 软硬解的选择

1. `--hwdec=no` 如果你有一个高端的CPU，可以无脑软解；  
如果你的处理器一般但片源基本正常（例如没有经常播放极端的4k60这类“高清病毒”的需求），软解也是正常的选择。
2. `--hwdec=yes` / `--hwdec=auto` 优先尝试纯硬解（原生硬解 native hwdec）。  
纯硬解对大多数人来说都是高效省电的选项，但不支持大量的滤镜和部分mpv选项（例如 `--video-rotate` 在该条件下仅支持90度的整数倍）  
`hwdec=yes` / `hwdec=auto` 会按照内部列表依次尝试，这也有概率回退到 `xxx-copy` 的解码模式。
3. `--hwdec=auto-copy` 弥补了纯硬解的不足，是相对的功耗均衡选项。  
`*-copy` 的解码方式意味着需要较强的内存显存带宽性能，尤其是当你尝试4k60fps这种非典型片源时。

>[!TIP]
>通常不必指定到具体的解码api。不是所有的硬解码api都能正确渲染（例如 `hwdec=dxva2` 存在错误的RGB颜色转换）。  
>
>RTX显卡用户可以使用 `hwdec=nvdec` 或 `hwdec=nvdec-copy` 来实现硬解部分YUV444像素格式；  

>[!CAUTION]
>另一个超前选择（可能存在问题）是 `hwdec=vulkan` / `hwdec=vulkan-copy` ，它对标准化的编码h26x有极致的优化，另见官方说明（Intel与AMD显卡用户需要设置对应的环境变量） [mpv#13909](https://github.com/mpv-player/mpv/discussions/13909)  
>
>`hwdec=d3d12va-copy` 未通过官方支持，但也可用。

>[!NOTE]
>不同的图形api所能支持的解码模式是不同的，进一步参考下文的 **“图形API的选择”** 。

可以使用profile来灵活设置自动切换，来满足不同格式匹配不同解码模式的需求，示例（如果使用mpv-lazy，则最好在 profiles.conf 中补充）
```ini
[native_hwdec_auto]
 profile-desc = 超过2k宽度的片源自动dx纯硬解
 profile-cond = width>=2000
 profile-restore = copy
 hwdec = d3d11va
```

## 图形API的选择

推荐直接使用 `--gpu-context` 而不是 `--gpu-api` 来指定，因为同个 gpu-api 下可以存在多个 gpu-context  

Windows系统下默认的 `gpu-context=d3d11` 通常是最高效的选项（但尚未支持 `--hwdec=nvdec` `--hwdec=vulkan` ，只能以 `nvdec-copy` `vulkan-copy` 的方式使用）  
AMD显卡用户推荐尝试 `gpu-context=winvk` ，

>[!IMPORTANT]
>Vulkan下存在一些明显差异： `--dither-depth=auto` 并不能有效检测实际位深，只能手动指定； `--ontop` 会导致全屏时强制进入独占模式）  

老旧平台或设备（此处特指系统或硬件没有d3d11的支持）可以首选尝试 `gpu-context=win`

## 乱码的日志文件

如果遇到播放一个文件便在对应路径生成类似 `mpv.20231104-115713-153.log` 的日志文件。这并非 mpv 自身的日志。根据之前的反馈，大概率来自其它软件的智障隐式层（比如 Wegame 可检查 
 `vulkaninfo` ）。  
解决方案： 系统环境变量添加 `VK_LOADER_LAYERS_DISABLE=VK_LAYER_TENCENT_wegame_cross_overlay`

## 音画不同步

#### - 仅画面加速
如果画面加速播放（Display FPS尝试推到极限），音频正常——  
在显卡驱动面板中给mpv单独设置垂直同步开启（如无特殊需求，不应修改全局垂直同步）  
**快速垂直同步**不是传统垂直同步  
G-Sync/Free-Sync 最好也一同单独（“监视器技术”项选择“固定刷新”）禁用（与 `--video-sync=display-resample` 的机制冲突）  
如果仍存在问题，尝试进一步设置“首选刷新率”项为“最高可用”  
<img width=500 src="https://hooke007.github.io/mpv-lazy/IMG/[04]%20sync-01.webp">

>[!TIP]
> 这里并不是说 G-Sync、Free-Sync、Adaptive-Sync 这些VRR技术完全不能使用。  
> display-resample 是mpv修改视频输出匹配显示，而VRR是修改显示输出匹配播放器的帧率，两者都能达到减少judder的作用。  
> VRR通常只对mpv全屏状态有效，而大部分视频的原始帧率为24FPS，这还存在其它的两个可能的问题，一是很多VRR的最低触发需求帧率为48FPS，二是如果显示帧率降到30FPS以下会较为明显的影响UI的操作体验，因此推荐禁用VRR。

#### - 跳转后错位
如果发生在使用VS补帧时跳转时间轴——  
使用`--hr-seek-framedrop=no`

#### - 音频独占
如果使用`--audio-exclusive=yes`，可能存在切换音轨时触发此现象。

#### - 与滤镜不兼容产生的音画偏移
这会随着播放时长的增长而越发明显（手动跳转一次可以再次对齐，但治标不治本）。  
常见的一种原因是：视频本身是 VFR（可变帧率），这很可能不兼容修改帧率类的滤镜。如果针对此类视频有补帧需求，当前只有svpflow和rife的**倍帧**模式能避免问题。  
另一种常见原因，虽然视频是恒定帧率但滤镜插入修改了帧速率的某滤镜导致了帧率可变。当前只能建议不要使用该滤镜。

## 音画整体有轻微加速或降速

如果启用 `--video-sync=display-resample` 会在原理上微调“速度”（这并不会更改`--speed`）；与此同时增大 `--video-sync-max-video-change` 的值会在部分场景进一步放大这种视听觉上的差异（懒人包为了25FPS片源而做了这个初始变动）。如果难以忍受就使用它的默认值（`1`）。

## 双显卡的指定

#### - 解码渲染
使用`--d3d11-adapter`设定对应显卡（如果使用`--gpu-context=winvk`则应使用`--vulkan-device`）

_或者进 Windows设置-图形设置-图形性能首选项，建立mpv专项指定对应显卡。_

#### - VS
编辑具体的vpy脚本，对于示例脚本，我通常在靠前的部分提供用户修改的选项。

_如果是k7sfunc，则自行阅读文档中对应模块的参数_


## 使用原版SVP Manager程序

设定`--input-ipc-server=mpvpipe`。  
如果它报错插件冲突，尝试移除mpv-lazy内的`vapoursynth64`文件夹

_如果你想使用原版mpv（建议直接使用它自带的mpv即原版）_


## 检查正在运行中的着色器

打开统计数据的第二页<kbd>shift+i</kbd>→<kbd>2</kbd>  
部分着色器存在触发条件，未满足条件则不触发。

_也可以从控制台<kbd>`</kbd>查看是否存在报错_

## windows11 24H2 未知卡顿

目前已知的共同点似乎只有win11 24H2 & d3d11 api这两方面，可能的表现为部分视频画面突然静止，声音正常播放（数秒后画面可能加速恢复播放，直至与音频对齐。）  
原因尚未确认 [问题1](https://github.com/shinchiro/mpv-winbuild-cmake/issues/705) [问题2](https://github.com/mpv-player/mpv/issues/15196) ，解决方式也不完全一致。（尝试使用 软解 或 `--gpu-context=winvk` 或 [mpo_disable（英伟达提供））](https://nvidia.custhelp.com/app/answers/detail/a_id/5157/~/after-updating-to-nvidia-game-ready-driver-461.09-or-newer%2C-some-desktop-apps) 或 [MPO-GPU-FIX](https://github.com/RedDot-3ND7355/MPO-GPU-FIX)）

## 启用全局 G-sync 卡顿

单独配置 mpv 不使用此功能，参见上文的 **“音画不同步”** 部分。

## 持续增长的帧延迟或丢帧

#### - display-resample
可能是由 `--video-sync=display-resample` 引发。
通常原因是超高刷新率（大于144Hz）导致的帧间隔太低而渲染器不足以在此时间内渲染完成一帧，尝试降低高级设置项。如果仍然无法满足要求，则使用默认的 `--video-sync=audio`

#### - 时间码错误
可能是由文件的时间码错误而引发。
在 input.conf 中添加快捷键设置：
```ini
<key> cycle correct-pts
```
可以在运行时临时启用它，对于其它正常文件应关闭此功能。

#### - 硬件性能羸弱
可能是解码（如果你在使用任何 `*-copy` 的硬解模式就切回 纯硬解或软解 试试），或渲染性能不足导致（降低其它设置、滤镜、着色器）...如果回归最低配置依然存在，大概率是硬件真的太弱。（无解）

## 全屏独占模式下卡顿

常见于使用`--gpu-context=d3d11`时，此时应尝试`--d3d11-flip=no`

## HDR转SDR色调映射时的画面亮度闪烁

可能是hdr相关的参数激进导致，尝试调节下列选项（仅仅作为示例，并不是万金油的值）
```ini
hdr-peak-decay-rate = 100
hdr-scene-threshold-low = 5.5
hdr-scene-threshold-high = 10
```

## HDR转SDR色调映射时的画面亮度过低

可能是hdr片源制作上的缺陷或过度不匹配。尝试 `--hdr-reference-white=100` ，详见 [#586](https://github.com/hooke007/mpv_PlayKit/discussions/586)

## 杜比视界偏色

`--vo=gpu` 不支持dovi的正常渲染，改用 `--vo=gpu-next` 。  
_但是 gpu-next 存在大量功能差异，参见 [#39](https://github.com/hooke007/mpv_PlayKit/discussions/39)_

>[!IMPORTANT]
>此处仅表示转换为一般SDR播放。如需模拟HDR直出，参见下文的 **“杜比视界模拟HDR直出”**。  

## 观看HDR时不做SDR转换

当前只推荐在 `gpu-next` 下使用。  
先启用系统HDR（默认快捷键 <kbd>Win</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd>），然后打开mpv，加载hdr视频。  

至少在 mpv.conf 中使用以下的参数
```ini
vo=gpu-next
target-colorspace-hint=yes
```

>[!TIP]
>（可选）并追加如下配置预设（如果使用mpv-lazy，则最好在 profiles.conf 中补充）
>```ini
>[HDR-direct]
>profile-cond=p["video-params/sig-peak"]>1 and p["video-params/gamma"]=="pq"
>profile-restore=copy
>target-trc=pq
>target-peak=1000 # 目标峰值亮度应以你的显示器实际为准
>```

#### - HDR直通

直通（透传 passthrough）是指交给显示设备处理映射，尽可能减少与避免mpv的相关处理。  
目前已知如果源的当前帧亮度高于设定的 `--target-peak` ，mpv会介入处理。

>[!NOTE]
>因此，如果你使用了上述的 **（可选）** 步骤，将 `[HDR-direct]` 这个profile中的 `--target-peak` 值设为最大即 10000

## 观看HDR时不做SDR转换（旧版）

_此方法仅凭回忆记录，未验证。_  
在 `--vo=gpu` 和 `--gpu-context=d3d11` 的条件下，先启用系统HDR（默认快捷键 <kbd>Win</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd>），然后打开mpv，加载hdr视频。  
明显缺点：暂停时画面过曝，可能受显卡驱动影响而无法工作。无法在sdr和hdr片源间自如切换。

## 杜比视界模拟HDR直出

请先完整阅读 **“观看HDR时不做SDR转换”**（非旧版） 部分。  
这只能在 `gpu-next` 下使用，在 mpv.conf 中使用以下的参数：  
```ini
vo=gpu-next
target-colorspace-hint=yes

##以下参数建议放进profile中处理
target-trc=pq
target-prim=bt.2020
target-peak=10000   # 由于内部限制，如不设置会自动为 203 （这极大压制了输出亮度）
```

## SDR实时转HDR直出

>[!NOTE]
>这里指的是mpv的原生功能  
>与Windows11的autoHDR 或 Nvidia的RTX HDR不兼容

请先完整阅读 **“观看HDR时不做SDR转换”** 部分。  
这只能在 `gpu-next` 下使用，在 mpv.conf 中使用以下的参数：  
```ini
vo=gpu-next
gpu-context=winvk
target-colorspace-hint=yes
inverse-tone-mapping=yes

##以下四项，如果有sdr hdr不同片源的混合直出需求，建议放进profile中处理
target-trc=pq
target-prim=bt.2020
##以下两项酌情使用（影响效果）
#target-peak=1000
#tone-mapping=hable
```

## 字幕无法加载

假定发生在SRT字幕上 :  
1. 文本编码非 UTF-8。请编辑以重保存为UTF-8格式，或者在mpv中使用参数 `--sub-codepage=GB18030` （通常只对中文字幕有效）  
2. 字幕内有实际的时间轴或其他格式错误

假定发生在ASS/SSA字幕上 :   
如果正确配置 `sub-auto=fuzzy` 且文件名合规的情况下，即使手动拖放字幕到窗口也无法加载，可能是字幕文件本身不合规。  
1. 一种可能是文本编码非 UTF-8
2. header不正确，并非以 `[Script Info]` （区分大小写） 为开头

## 字幕错位

通常发生在ASS/SSA字幕上。  
一种可能情况是字幕是针对16比9的原始帧设计制作的，而压制作品处理过程中裁切了帧内黑边导致的错位。  
常用的解决方法是滤镜填充恢复原始帧比例，这里建议用 input.conf 快捷键方案临时启用
```
<key> vf toggle pad=aspect=16/9:x=-1:y=-1
```

## 高级字幕的异常拉伸

通常仅发生在ASS/SSA字幕上。  

#### - 斜向夸张变形

原因可能是字幕制作不规范。  
在 mpv.conf 中使用以下的一项参数
```ini
sub-ass-use-video-data = none
## 或者
sub-ass-use-video-data = aspect-ratio
```
>[!WARNING]
>这会使部分字幕的边框阴影加粗，如果很在意这个缺陷，建议转 input.conf 制作运行时切换的方案。  
>此示例及产生的副作用参见 [#310](https://github.com/hooke007/mpv_PlayKit/discussions/310#discussion-5192039)

>[!NOTE]
>>旧版本mpv使用该参数替代 `sub-ass-vsfilter-blur-compat=no`

#### - 仅宽度被拉伸

另一种情况发生在源视频为非常规比例，而字幕制作时并不匹配。  
<img width=400 src="https://github.com/hooke007/mpv_PlayKit/assets/41094733/b2be2e71-c3d8-47c2-826f-20b43d44d8c5"> ... <img width=400 src="https://github.com/hooke007/mpv_PlayKit/assets/41094733/ca337b99-5954-49b1-a5cc-de1ae3f60c93">

建议用 input.conf 快捷键方案临时禁用
```ini
<key> cycle-values sub-ass-use-video-data none all
```

>[!NOTE]
>>旧版本mpv使用该方法替代 `<key> cycle sub-ass-vsfilter-aspect-compat`

## 复杂特效字幕部分掉帧

通常仅发生在ASS/SSA字幕上。

#### - 回退默认的同步模式
如果`--interpolation=no`（禁用帧混成）无改善，则进一步使用`--video-sync=audio`，代价是judder的回归。

#### - 限制字幕的渲染区域
也可以使用`--blend-subtitles=video`，但此后就无法使字幕输出在黑边（即`--sub-ass-force-margins=yes`无效）

#### - 暂时剥离特效
可以在input.conf（mpv-lazy则对应input_uosc.conf）中新增快捷键以供在运行时启用
```
<key> cycle-values sub-ass-override "yes" "strip"
```


## 高级次字幕

mpv渲染ASS次字幕时默认剥离所有效果以类似SRT的方式渲染，在 mpv.conf 中更改此参数可使其的渲染行为贴合主字幕。
```ini
secondary-sub-ass-override=yes
```
mpv默认将次字幕置于顶部输出，更改此参数可恢复预设位置。
```ini
secondary-sub-pos=100
```


## 切换音频输出设备

#### - 使用mpv脚本
例如仓库内的 input_plus.lua 可以快速实现按键切换。

#### - 使用系统的原生功能
<img width=300 src="https://hooke007.github.io/mpv-lazy/IMG/[04]%20cycle-audio-01.webp">

#### - 使用设备名手动指定
参考如下步骤操作即可 ——  
mpv主程序所在路径打开终端，输入运行；
```ps
./mpv --audio-device=help
```
<img width=600 src="https://hooke007.github.io/mpv-lazy/IMG/[04]%20cycle-audio-02.webp">

获取设备ID或全名后，在 mpv.conf 即可指定启动时使用的设备；
```ini
# 法一：使用ID
audio-device="wasapi/{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}"

# 法二：使用名称（更推荐这种方式，因为ID可能由于驱动更新或其它因素发生变化）
audio-device="wasapi/SPDIF 接口 (SC203 Speaker)"
```
或 input.conf 中在指定的多个设备间切换
```
<key> cycle-values audio-device "wasapi/{bddcc18d-3c9b-4884-abd2-ea5e8e94beb1}" "wasapi/{03ef5a21-304e-4ba8-85d6-808a16295234}"
```


## 声道平衡

当前仅处理立体声道有较为可行的方案，参见脚本 https://gist.github.com/hooke007/8bfe362a45ba20467de057b71fcc084c


## 多声道音频的下混

具体表现为播放5.1声轨的片源声音很小。可以手动指定混成至立体声，mpv.conf中使用如下参数（mpv-lazy已默认启用）——
```ini
audio-channels=stereo
```

>[!IMPORTANT]
>此处不使用 `--ad-lavc-downmix=yes` （解码器下混），因为在解码端执行下混之后，mpv识别到的声道不再大于2，所以不会触发mpv的下混功能。  
>`--ad-lavc-downmix` 简单粗暴效果较差且不适用于所有音源，为确保更好的效果和始终执行所需的下混功能，因此这里采用mpv的下混。

#### - 人声增强

通常发生在 **“多声道音频的下混”** 处理后，由于算法的缺陷可能使得人声的响度依旧偏低。  

法一：  
使用脚本 https://gist.github.com/hooke007/1ead3a9b9196d5de69e8d37add889efb

<s>法二：</s>  
（存在问题，暂不要使用；但是如果你不使用 **“多声道音频的下混”** ，则可以正常生效）  
最简单的处理方式为使用配置预设按条件使用如下的音频滤镜：（如果使用mpv-lazy，则最好在 profiles.conf 中补充）
```ini
[louder_speaking]
profile-cond=p["audio-params/channel-count"]>2
af-pre=@vocal:loudnorm

[louder_speaking-alt]
profile-cond=p["audio-params/channel-count"]<=2
af-remove=@vocal
```

P.S. 其它音频增益类滤镜： loudnorm 不是唯一的选择，其它可用参考 https://github.com/mpv-player/mpv/issues/10767

## 填满画面播放

或者也有人称为播放无黑边。有放大画面、裁切画面、拉伸变形等原生实现的方法，也有外部第三方脚本辅助。  
- 偏向平衡性的方法（mpv.conf 中写入） `--panscan=1` 。
- 保留全部画面内容的方法 `--video-aspect-override=16/9` 。主要缺点：画面形变可能过度（可以考虑追加使用 NLS_RT.glsl 着色器改良画面）

>[!NOTE]
>有的“黑边”实际上硬编码在视频帧内，此类黑边为“画面内容”而不是帧与播放器窗口间的空隙，因此不能简单的用上述方法之一移除“黑边”。  
>推荐在 input.conf 中临时性的使用 [`set video-crop ?x?`](https://mpv.io/manual/master/#options-video-crop) 切掉黑边，并设置 `--panscan=1` 。

## WIN11 SDR输出的色彩异常

可能是win11新引入的色彩管理中的选项导致。尝试关闭ACM “设置-系统-屏幕-颜色配置文件-自动管理应用的颜色”。
<img height=200 src="https://github.com/user-attachments/assets/c2800386-31b2-42f8-87b3-61e576ce2071">

## AVC444p10视频播放时绿屏

如果文件本身无错误。可能是压制者使用了旧版的x264编码器。  
<img width=300 src="https://hooke007.github.io/mpv-lazy/IMG/[04]%20x264old-01.webp">  
使用 `--vd-lavc-assume-old-x264=yes` 可以解决这个问题，但是不建议常驻这个设置。

法一：推荐使用仓库中的 input_plus.lua 脚本，绑定快捷键来运行时切换解决。
```
<key> cycle vd-lavc-assume-old-x264 ; script-binding input_plus/trackV_refresh
```
法二：参考前文的 **“特定单个文件的设置”** 小节

## 保存运行时修改过的选项

mpv原版不提供这个功能。mpv-lazy使用脚本 save_global_props.lua 来指定退出前保存的属性，可编辑对应的脚本设置文件 save_global_props.conf 来指定你想要保存的属性。

_`--save-position-on-quit=yes`并非你想象的保存播放器的状态，它只针对具体的每个文件分别存储属性，并在二次播放对应文件时应用；  
`--watch-later-options` 保存的属性不应与 save_global_props 重合_

## 区分不同色度还原算法

[`--cscale`](https://mpv.io/manual/master/#options-cscale)

一般视频看不出来？正常，首先人眼对亮度平面的敏感度远高于色度平面；其次，因为你没有特殊的母源作为参考。  
[chroma-444.png](https://github.com/hooke007/mpv_PlayKit/blob/obs/Temp/IMG/chroma-444.png) 当基准， [chroma-420.jpg](https://github.com/hooke007/mpv_PlayKit/blob/obs/Temp/IMG/chroma-420.jpg) 是经过预处理的色度半采样成品，分别打开多个mpv空窗口，分别拖入进行对比。

按以下流程操作：  
- 在 **mpv.conf** 中设置 `image-display-duration=inf` 防止1秒读图后自动关闭
- 在 **input.conf** 中添加以下这行代码，就可以在运行时使用快捷键快速切换色度升频的算法，即时观看差异。  
  ```
  <key> cycle-values cscale "bilinear" "spline36" "sinc" "lanczos" "jinc" "bicubic" "catmull_rom"
  ```  
  不嫌烦的话，也可以在运行时调出控制台console，输入例如 `set cscale ewa_lanczos` 的命令手动切换某个算法  
（当然也别忘了和高质量的色度升频着色器 [KrigBilateral](https://github.com/hooke007/mpv_PlayKit/blob/main/portable_config/shaders/KrigBilateral.glsl) 作对比）

我的简单测试结果 —— 从左上到右下分别是：无损源，bilinear，catmull_rom，KrigBilateral  
在这个案例下KrigBilateral几乎完美的还原了损失的色彩，但在实际影片中的绝大多数场景下，除了nearest外几乎很难感知差异（会产生色度锯齿）。所以建议在资源有限的情况下不要浪费性能在--cscale上  
<img width=800 src="https://github.com/hooke007/mpv_PlayKit/blob/obs/Temp/IMG/chroma-diff.png">

>[!TIP]
>这是极端特例，图中字母笔画只有1像素宽度，这是形成如此巨大反差的最大因素；  
>其次常规的视频已经是色度压缩后的产物，没有真“原始”画面作为参照。  
>在一般的视频画面帧中，几乎不存在上述案例中这种完美的情况，所以这并不具备符合现实场景的画质比较价值。

## 渲染流程

- 整体
```mermaid
graph LR
	0[video<br>视频源] --> 1[lavfi-complex<br>复合滤镜] --> 2[vf<br>视频滤镜链] --> 3[shader<br>着色器系统]
```
对于上面三个大类来说，调用顺序是固定的，不因你的参数应用顺序发生改变。例如你在运行时先启用着色器，后开启滤镜，mpv始终先应用滤镜而后应用着色器。  
因此在庞观上可用的优化手段仅有减少启用的功能分类，减少每个分类下使用的子项目数量。

- 细分

对vf来讲，其子项目的调用顺序由用户指定。  
>例如 `--vf=vflip,scale=-2:720,vapoursynth="test.vpy"` 即先垂直翻转，再缩放，最后应用vs滤镜。

调用顺序的改变也影响效果的改变，在不影响结果的前提下，可以合并同类滤镜减少性能损耗。  
>例如 `--vf=vapoursynth="test1.vpy",vapoursynth="test2.vpy"` 即如果你需要调用两次vs滤镜的不同脚本，建议手动合并两脚本实现只调用一次该滤镜 `--vf=vapoursynth="test3.vpy"` 。  
这也是 k7sfunc 产生的初衷，详情参见对于文档 [《vpy的设计与优化思路》](https://github.com/hooke007/mpv_PlayKit/discussions/313)

对shader来讲，这是个十分复杂的子流程（参见 [《着色器处理阶段》](https://hooke007.github.io/official_misc/VO_shader_stages.html)）  
内置着色器（例如最常见的 `--scale` ）它的应用顺序是始终固定的。  
但用户着色器（参见 [《第三方用户着色器》](https://hooke007.github.io/unofficial/mpv_shaders.html)）的情况要复杂的多，单个着色器甚至可能会绑定到多个不同阶段。  

>以相对简单的着色器为例一，adaptive_sharpen（位于OUTPUT HOOK） adaptive_sharpen_luma（位于源HOOK LUMA）不因你的调用顺序改变应用顺序，  
即使 `--glsl-shaders=adaptive_sharpen.glsl;adaptive_sharpen_luma.glsl` 也始终先运行 adaptive_sharpen_luma 而后  adaptive_sharpen  
例二，对于作用于同一阶段的用户着色器，以你的调用顺序为准。  
例如 `--glsl-shaders=Anime4K_Restore_CNN_L.glsl;Anime4K_Denoise_Bilateral_Mean.glsl` 即先应用 Anime4K_Restore_CNN_L 而后 Anime4K_Denoise_Bilateral_Mean
