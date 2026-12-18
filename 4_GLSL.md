# 用户着色器

_点击段标题右侧的emoji可跳转到对应的文件夹_

>[!Important]
>> 旧版文档 [<s>《第三方用户着色器》</s>](https://hooke007.github.io/unofficial/mpv_shaders.html) 大部分内容已过时/存在错误。如有冲突的描述，以下文为准。  
>
> 本章为用户着色器的基础说明和各族类的适用范围简介；  
> 带参数着色器的使用文档见 [**《着色器的运行时可调节参数一览》**](https://github.com/hooke007/mpv_PlayKit/discussions/410)

## 必要说明

1. 当你在使用 [`--glsl-shaders="~~/shaders/xxxx.glsl"`](https://mpv.io/manual/master/#options-glsl-shaders) 的时候，mpv读取你指定的着色器脚本文件（无扩展名限制）。  
着色器脚本文件通常由多个HOOK块代码构成，每一块HOOK你可以理解成一个“小着色器”，每个“小着色器”前后“串联”协同工作组成这个完整的着色器文件。  
2. 你可以打开一个着色器脚本文件，了解它的首个块指向的纹理 `//!HOOK XXX` ，这通常决定了整个着色器在渲染流水线中的起始插入或工作的位置。  
用户着色器常见关联的纹理工作排序：（完整内容可稍后进一步阅读 [《vo_gpu的着色器处理阶段》](https://hooke007.github.io/official_misc/VO_shader_stages.html)）  
<kbd>LUMA</kbd> ➡️ <kbd>CHROMA</kbd> ➡️ <kbd>NATIVE</kbd> ➡️ <kbd>MAINPRESUB</kbd> 或 <kbd>MAIN</kbd> ➡️ <kbd>POSTKERNEL</kbd> ➡️ <kbd>SCALED</kbd> ➡️ <kbd>OUTPUT</kbd>  
不同着色器的如果首个块HOOK的纹理不同，它们会严格按照纹理位置依次工作，不因参数`--glsl-shaders`指定的顺序而改变；如果二者的首个块HOOK的纹理相同，这通常可以通过前述的参数影响实际的工作流程。  
>[!Caution]
>>最好遵守HOOK顺序正确排列着色器顺序，否则仍然可能造成着色器读取的纹理信息的混乱而产生一些意外的变化。
3. 有的着色器脚本内含有代码段落 `//!PARAM XXX` ，这表示这个着色器支持在运行时变更内部参数实现不同的效果。具体的操作及文件参数列表可参见置顶的 **《着色器的运行时可调节参数一览》** 。  
4. 有的着色器脚本内的块里有触发条件 `//!WHEN XXX` ，这表示这段HOOK块只在满足所设置的条件时才会触发工作。  
可以通过stats统计信息的第二页查看当前实际工作的块数量，通过工作的块数量可以了解你所指定的着色器是否 未激活/局部/完整激活。

## 各族简介

>[!Tip]
>>本仓库的所有着色器进行了统一的内部描述格式化，大多数做了一定程度的修改（可能与原开发者的版本表现/质量不一致），有的着色器是自制。  
>>旧版文档中列出了大部分的来源，此处不再赘述。  
>>另有一些推荐的定向用途的着色器未收录，可参见 [《未整合的着色器列表》](https://github.com/hooke007/mpv_PlayKit/discussions/596)。

本仓库的通用变体命名解释：
|||
|-|-|
| `_2x` `_x2` | 放大倍率（数字为宽高的放大系数） |
| `_CC` | 原型着色器存在色彩偏移缺陷，使用后期矫正作补偿 |
| `_CMP` | 该着色器的类型为计算着色器（可能只适用于部分甚至单个图形后端） |
| `_FX` | 带动态效果 |
| `_lite` `_Lite` | 轻量版/简化版/快速版（并不等价于质量差） |
| `_luma` | 该着色器的起始工作阶段为 `LUMA` |
| `_md` `_ms` | 该着色器的起始工作阶段为 `POSTKERNEL` |
| `_rgb` `_RGB` | 该着色器的起始工作阶段为 `MAIN` |
| `_RT` | 该着色器支持运行时调节内部参数（使用方式参见前文的文档） |
| `_scl` | 该着色器的起始工作阶段为 `SCALED` |
| `_dx` | 兼容图形后端 `d3d11` 的特调变体（如果原版无法运行就切换到它） |
| `_vk` | 须要在mpv中指定图形后端 `vulkan` |
| `_TEX` | 在着色器内，权重以纹理块而不是直接内联的形式存在 |

***

### ^AA [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/AA)

> 非族。仅表示把部分抗锯齿算法归于此条目下。

|||||
|-|-|-|-|
| AXAA | <kbd>MAIN</kbd> | 后处理抗锯齿 | FXAA改版 |
| AXAA_md | <kbd>POSTKERNEL</kbd> | 给 `--dscale` 附加抗锯齿 |
| DLAA_RT | <kbd>MAIN</kbd> | 后处理抗锯齿 | _和英伟达没关系_ |
| DLAA_md_RT | <kbd>POSTKERNEL</kbd> | 给 `--dscale` 附加抗锯齿 |
| FAAA_RT | <kbd>MAIN</kbd> | 后处理抗锯齿 | FXAA改版 |
| FAAA_md_RT | <kbd>POSTKERNEL</kbd> | 给 `--dscale` 附加抗锯齿 |
| Intel_CMAA2_lite | <kbd>MAIN</kbd> | 后处理抗锯齿 | Magpie版 |
| Intel_CMAA2_lite_md | <kbd>POSTKERNEL</kbd> | 给 `--dscale` 附加抗锯齿 |
| SMAA_lite_RT | <kbd>MAIN</kbd> | 后处理抗锯齿 |
| SMAA_lite_md_RT | <kbd>POSTKERNEL</kbd> | 给 `--dscale` 附加抗锯齿 | 需要 `--linear-downscaling=yes` |

>[!Note]
>>对于 `md` 变体，也可以选择关闭内置算法的抗锯齿 `--correct-downscaling=no` ，完全交给你选择的AA算法处理，但效果未必理想。

### ACNet [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/ACNet)

仅适合2D动画的超分降噪算法

当前版本为v3.2，变体 `Legacy` 为版本v3.1；ARNet的架构为ResNet（ACNet为CNN）  
变体 `gan` 表示细节增强；变体 `box` 表示线条恢复优化（可能导致模糊） ；变体 `hdn` 表示降噪  
变体质量由低到高排序（性能需求相反） `B4` `B8` `B16` `B18` `B32` `B64`  

|||||
|-|-|-|-|
| ACNet_F8B4 | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| ARNet_F8B8 | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |

### Adaptive_sharpen [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/Adaptive_sharpen)

锐化算法

|||||
|-|-|-|-|
| Adaptive_sharpen_RT | <kbd>SCALED</kbd> | 锐化 |
| Adaptive_sharpen_lite_luma_RT | <kbd>LUMA</kbd> | 锐化（luma平面） | igv版 |
| Adaptive_sharpen_lite_RT | <kbd>SCALED</kbd> | 锐化 | igv版 |

### AiUpscale [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/AiUpscale)

基于FSRCNNX架构的超分算法

全系为 <kbd>LUMA</kbd> ；全系为放大固定倍率 2x 3x 4x ；触发的起始倍率分别为1.2 2.2 3.2  
变体`_LineArt`为2D动画特调，变体`_Photo`适合实景

### AMD_CAS [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/AMD)

锐化算法

|||||
|-|-|-|-|
| AMD_CAS_AIO_RT | <kbd>MAIN</kbd> | 锐化/放大+锐化 | 如果需要放大，触发的起始倍率 1.0 |
| AMD_CAS_luma_RT | <kbd>LUMA</kbd> | 锐化 |
| AMD_CAS_scl_RT | <kbd>SCALED</kbd> | 锐化 |
| AMD_BCAS_RT | <kbd>MAIN</kbd> | 锐化 | 带双边权重调节 |

### AMD_FSR [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/AMD)

上采样+锐化算法  
FSR1由两部分算法合成，easu一个类lanczos2的上采样算法与rcas锐化。  
变体 `_EASU` 即仅保留上采样部分  
变体 `_RCAS` 即仅保留锐化部分  

|||||
|-|-|-|-|
| AMD_FSR1_luma_RT | <kbd>LUMA</kbd> | 放大+锐化（luma平面） | “放大”触发的起始倍率 1.0 |
| AMD_FSR1_RT | <kbd>MAIN</kbd> | 放大+锐化 | “放大”触发的起始倍率 1.0 |
| AMD_FSR1_lite_RT | <kbd>MAIN</kbd> | 放大+锐化 | “放大”触发的起始倍率 1.0 |
| AMD_FSR1_EASU_luma | <kbd>LUMA</kbd> | 放大（luma平面） | 触发的起始倍率 1.0 |
| AMD_FSR1_EASU | <kbd>MAIN</kbd> | 放大 | 触发的起始倍率 1.0 |
| AMD_FSR1_RCAS_luma_RT | <kbd>LUMA</kbd> | 锐化（luma平面） |
| AMD_FSR1_RCAS_RT | <kbd>MAIN</kbd> | 锐化 |
| AMD_FSR1_RCAS_scl_RT | <kbd>SCALED</kbd> | 锐化 |

### Ani [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/Ani)

基于ARTCNN架构的仅适合2D动画的超分算法

|||||
|-|-|-|-|
| Ani4Kv2_ArtCNN_C4F32_i2 | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| AniSD_ArtCNN_C4F32_i4 | <kbd>LUMA</kbd> | 放大2倍（仅适合低清2D动画） | 触发的起始倍率 1.2 |

### Anime4K [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/Anime4K)

仅适合2D动画的超分算法

变体质量由低到高排序（性能需求相反） `_US` `_S` `_M` `_L` `_VL` `_UL` `_UUL`  
变体 `_AA` `_Soft` 带自抗锯齿效果  
变体 `_DoG` 表示高斯差分去模糊  

|||||
|-|-|-|-|
| Anime4K_3DGraphics_Upscale_x2_US | <kbd>MAIN</kbd> | 放大（仅适合3D游戏） |
| Anime4K_AIO_optQ | <kbd>MAIN</kbd> | 锐化+放大2/4倍 | “放大”触发的起始倍率 1.2 |
| Anime4K_AutoDownscalePre_x2 | <kbd>MAIN</kbd> | 特殊，仅用于两次整数倍放大之间（通用） |
| Anime4K_AutoDownscalePre_x4 | <kbd>MAIN</kbd> | 特殊，仅用于两次整数倍放大之间（通用） |
| Anime4K_Clamp_Highlights | <kbd>MAIN</kbd> | 抗振铃 |
| Anime4K_Darken | <kbd>MAIN</kbd> | 加深线条颜色 |
| Anime4K_Deblur | <kbd>MAIN</kbd> | 去模糊 |
| Anime4K_Denoise_Bilateral | <kbd>MAIN</kbd> | 降噪 |
| Anime4K_Restore | <kbd>MAIN</kbd> | 伪影修复、锐化 |
| Anime4K_Thin | <kbd>MAIN</kbd> | 收细线条 |
| Anime4K_Upscale | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| Anime4K_Upscale_Deblur | <kbd>MAIN</kbd> | 放大2倍+去模糊 | 触发的起始倍率 1.2 |
| Anime4K_Upscale_Deblur_Original_x2 | <kbd>MAIN</kbd> | 放大2倍+去模糊 |
| Anime4K_Upscale_Denoise | <kbd>MAIN</kbd> | 放大2倍+降噪 | 触发的起始倍率 1.2 |
| Anime4K_Upscale | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| Anime4K_Upscale_DTD_x2 | <kbd>MAIN</kbd> | 放大2倍+Darken-Thin-Deblur | 触发的起始倍率 1.2 |
| Anime4K_Upscale_Original_x2 | <kbd>MAIN</kbd> | 放大2倍 |

### ArtCNN [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/ArtCNN)

仅适合2D动画的超分算法

变体 `_DS` 表示带降噪（偏锐利）  
变体 `_DN` 表示带降噪  
变体质量由低到高排序（性能需求相反） `_C4F8` `_C4F16` `_C4F32`  
变体 `_Legacy` `_v0` 都是旧版本  

|||||
|-|-|-|-|
| ArtCNN_C4F16 | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| ArtCNN_Legacy_C4F16_DS_YCbCr | <kbd>CHROMA</kbd> | 色度还原 |
| ArtCNN_Legacy_C4F16_RGB | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| ArtCNN_Legacy_C4F32_Chroma | <kbd>CHROMA</kbd> | 色度还原 |

### ^Canvas [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/Canvas)

> 非族。仅表示部分画布类工具的集合。

|||||
|-|-|-|-|
| box_crop_RT | <kbd>OUTPUT</kbd> | 裁切每边的自定义像素 |
| box_pad_ada | <kbd>MAIN</kbd> | 自适应填充黑边 | 仅适合与 [`--keepaspect=no`](https://mpv.io/manual/master/#options-keepaspect) 一起使用 |
| flip_RT | <kbd>MAINPRESUB</kbd> | 翻转 |
| keystone_adjust_RT | <kbd>OUTPUT</kbd> | 梯形校正 |
| kNLS_RT | <kbd>SCALED</kbd> | 特殊，用于非线性拉伸 | 仅适合与 [`--keepaspect=no`](https://mpv.io/manual/master/#options-keepaspect) 一起使用 |
| NLS_RT | <kbd>MAINPRESUB</kbd> | 特殊，用于非线性拉伸 | 仅适合与 [`--keepaspect=no`](https://mpv.io/manual/master/#options-keepaspect) 一起使用 |
| pan_RT | <kbd>MAINPRESUB</kbd> | 画面平移 |
| rotate_RT | <kbd>MAINPRESUB</kbd> | 画面旋转 |
| rotateR_FX_RT | <kbd>OUTPUT</kbd> | 旋转动效 | 在音频播放场景下，需要辅助的脚本命令 |
| zoom_RT | <kbd>MAINPRESUB</kbd> | 画面变焦 |

|||||
|-|-|-|-|
| AMD_FidelityFX_Lens_RT | <kbd>MAIN</kbd> | 色差&暗角&胶片颗粒 |
| ASCII_art | <kbd>MAIN</kbd> | 伪ASCII艺术化渲染 |
| MandelbrotSet_lite_FX_RT | <kbd>OUTPUT</kbd> | 曼德博集合动效 | 在音频播放场景下，需要辅助的脚本命令 |
| MandelbrotSet_p3d_FX_RT | <kbd>OUTPUT</kbd> | 曼德博集合动效 | 在音频播放场景下，需要辅助的脚本命令 |
| Seascape_FX_RT | <kbd>OUTPUT</kbd> | 海景动效 | 在音频播放场景下，需要辅助的脚本命令 |

>[!Note]
>>上述的辅助的脚本命令见 [input_plus 的指令说明 **OSD3** 部分](https://github.com/hooke007/mpv_PlayKit/discussions/615)

### CfL [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/CfL)

Chroma from Luma  
用亮度平面的信息做引导，进行色度平面还原的类似算法集合。  

> 双刃剑效应：  
> 通常比常规算法更好的提升色度清晰度，也会在亮度与色度弱相关的地方过度脑补。  
> 受亮度平面的质量影响极大，而且因亮度平面的分辨率增大而成倍增加计算成本。

||||
|-|-|-|
| CfL_Prediction_RT | <kbd>CHROMA</kbd> |
| CfL_Prediction_Lite | <kbd>CHROMA</kbd> | CfL_Prediction的简化版 |
||||
| kACfL_RT | <kbd>CHROMA</kbd> |
||||
| JointBilateral_RT | <kbd>CHROMA</kbd> |
| FastBilateral_RT | <kbd>CHROMA</kbd> | JointBilateral的简化版 |
| KrigBilateral | <kbd>CHROMA</kbd> |

### ^color [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/color)

色彩处理工具

|||||
|-|-|-|-|
| color_alt_luma | <kbd>LUMA</kbd> | 反转亮度 |
| color_alt_rgb | <kbd>MAINPRESUB</kbd> | 反色 |
| color_BlindAid_RT | <kbd>OUTPUT</kbd> | 色觉辅助 |
| color_hold_RT | <kbd>OUTPUT</kbd> | 保留指定色彩 |
| color_temperature_RT | <kbd>MAIN</kbd> | 色温调节 |
| colorlevel_expand | <kbd>MAINPRESUB</kbd> | 动态范围扩展（有限转全范围） |
| colorlevel_expand_chroma | <kbd>CHROMA</kbd> | 动态范围扩展（有限转全范围） |
| colorlevel_expand_luma | <kbd>LUMA</kbd> | 动态范围扩展（有限转全范围） |
| colorlevel_shrink | <kbd>MAINPRESUB</kbd> | 动态范围收缩 |
| colorprim_601_to_709 | <kbd>MAINPRESUB</kbd> | 色域601转709 |

### CuNNy [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/CuNNy)

仅适合2D动漫的超分算法

变体质量由低到高排序（性能需求相反） `_veryfast` `_faster` `_fast` `_2x12` `_3x12` `_4x12` `_4x16` `_4x24` `_4x32` `_8x32`  
变体 `_DS` 表示带降噪  
变体 `_SOFT` 带自抗锯齿效果  

|||||
|-|-|-|-|
| CuNNy_2x12_DS | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |

### ^Deband [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/Deband)

> 非族。仅表示把所有去色带算法归于此条目下。

|||||
|-|-|-|-|
| hdeband | <kbd>LUMA</kbd> <kbd>CHROMA</kbd> <kbd>RGB</kbd> | 源去色带 |
| hdeband_rgb_RT | <kbd>MAIN</kbd> | 后处理去色带 |
| kgradfun_RT | <kbd>LUMA</kbd> <kbd>CHROMA</kbd> <kbd>RGB</kbd> | 源去色带 |
| neo_f3kdb_luma_RT | <kbd>LUMA</kbd> | 亮度去色带 |
| neo_f3kdb_rgb_RT | <kbd>MAIN</kbd> | 后处理去色带 |

### dehaasn [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/dehaasn)

> 某核心开发者说这类算法没有意义。因此该系列叫“反哈斯”

|||||
|-|-|-|-|
| dehaasn | <kbd>LUMA</kbd> 或 <kbd>CHROMA</kbd> | 预缩小亮度和色度平面 | 仅限在片源尺寸远大于输出尺寸时使用 |
| dehaasn_ads_luma_RT | <kbd>LUMA</kbd> | 特殊，仅用于两次整数倍放大之间（通用） |
| dehaasn_ads_rgb_RT | <kbd>MAIN</kbd> | 特殊，仅用于两次整数倍放大之间（通用） |

### ^deint [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/deint)

单帧反交错/去隔行

|||||
|-|-|-|-|
| deint_swa | <kbd>NATIVE</kbd> | 反交错 |
| deint_swa_luma | <kbd>LUMA</kbd> | 反交错 |
| deint_swa_RT | <kbd>SCALED</kbd> | 反交错 |

### DPID [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/DPID)

Rapid, Detail-Preserving Image Downscaling  
尝试保留高频细节与纹理的强感知降采样算法  

|||||
|-|-|-|-|
| DPID_RT | <kbd>MAIN</kbd> | 缩小到目标尺寸 |
| DPID_lite_RT | <kbd>MAIN</kbd> | 缩小到目标尺寸 | Magpie版 |
| kDPID_luma_RT | <kbd>LUMA</kbd> | 缩小到目标尺寸 |
| kDPID_rgb_RT | <kbd>MAIN</kbd> | 缩小到目标尺寸 |
| kDPID_md_RT | <kbd>POSTKERNEL</kbd> | mpv原生dscale优化 | 特殊，仅适合和 `--dscale` 一起使用 |

>[!Caution]
>>变体 `luma` 不太匹配和其它用户着色器一同使用的场景。  
>>变体 `ms` 须要固定mpv参数 `--linear-downscaling=no`

### Edge [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/Edge)

源自 EdgeScale 的内置算法，带有可选的色彩美化。

变体 `_NC` 为仅锐化不带放大的版本。

|||||
|-|-|-|-|
| Edge_RT | <kbd>MAIN</kbd> | 放大 | 触发的起始倍率 1.0 ；可选调色 |
| Edge_NC_RT | <kbd>OUTPUT</kbd> | 锐化 | 可选调色 |

### EDI [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/EDI)

基于边缘导向插值的技术范畴的近似算法集合。  
可分为人工神经网络派 nnedi nnedi2 nnedi3 与传统数学计算派 DCCI EDI ICBI NEDI eedi2 eedi3   

nnedi3的变体质量由低到高排序（性能需求相反） `_nns16` `_nns32` `_nns64` `_nns128` `_nns256`  
nnedi3的变体 `_win8x4` `_win8x6` 的差异为内部的窗口参数  

|||||
|-|-|-|-|
| DCCI_RT | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| DCCI_rgb_RT | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| DCCI_organa_hqx_RT | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| DCCI_organa_hqx_rgb_RT | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| ICBI_RT | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| NEDI_Fast_luma_RT | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| NEDI_MPDN_luma | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| nnedi3_nns16_win8x4 | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| nnedi3_nns16_win8x6 | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |

### ^eq [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/eq)

调色板

|||||
|-|-|-|-|
| eq_clarity_RT | <kbd>MAIN</kbd> | 局部对比度调节 |
| eq_classic_RT | <kbd>MAIN</kbd> | 仿单色胶片质感 |
| eq_ColorBlindSim_RT | <kbd>SCALLED</kbd> | 色盲模拟 |
| eq_HDRR_faux_RT | <kbd>MAIN</kbd> | 类HDRR（伪hdr） |
| eq_HDRR_kfaux_RT | <kbd>LUMA</kbd> | 类HDRR（伪hdr） |
| eq_ntsc_RT | <kbd>MAIN</kbd> | 仿NTSC电视色彩 |
| eq_rgb_RT | <kbd>MAIN</kbd> | 任意偏移RGB值 |
| eq_temperature_RT | <kbd>MAIN</kbd> | 色温增益 |
| eq_yiq_RT | <kbd>MAIN</kbd> | 任意偏移RGB值 |
| kVibrance_RT | <kbd>MAIN</kbd> | 高级饱和度调节 |

### ESPCN [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/ESPCN)

古典端侧超分算法

大型的计算着色器，初次加载需要一定的预编译等待时间（程序可能会暂时冻结）。

|||||
|-|-|-|-|
| aoxo_superres_best | <kbd>MAIN</kbd> | 放大 | 触发的起始倍率 1.2 2.2 |
| Lornatang_espcn_T91 | <kbd>LUMA</kbd> | 放大 | 触发的起始倍率 1.2 2.2 3.2 |

### ESRGAN [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/ESRGAN)

热门超分算法 Real-ESRGAN（仅SRVGGNet架构版）

巨型的计算着色器，初次加载需要一定的预编译等待时间（程序可能会暂时冻结）。

|||||
|-|-|-|-|
| k7_modernAnime_FHD | <kbd>MAIN</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |
| NevermindNilas_Cyte‎ | <kbd>MAIN</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |
| the_database_AnimeJaNai | <kbd>MAIN</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |
| W2xEX_AnimeVideo | <kbd>MAIN</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |
| W2xEX_Omni | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| Zarxrax_Anime1080Fixer | <kbd>MAIN</kbd> | 去模糊（仅适合2D动画） |
| Zarxrax_DigitalFlim | <kbd>MAIN</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |
| Zarxrax_HurrDeblur | <kbd>MAIN</kbd> | 去模糊（仅适合2D动画） |


### FSRCNNX [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/FSRCNNX)

古典超分算法 SRCNN 的简化版

变体质量由低到高排序（性能需求相反） `_8_0_4_1` `_16_0_4_1` `_56_16_4_1`  
变体 `fastv2` 仅适合2D动画与电子游戏  

|||||
|-|-|-|-|
| FSRCNNX_x2_8_0_4_1 | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| FSRCNNX_x2_8_0_4_1_LineArt | <kbd>LUMA</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |
| FSRCNNX_x2_16_0_4_1_anime_distort | <kbd>LUMA</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |

### guided [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/guided)

何恺明细节增强/平滑算法

|||||
|-|-|-|-|
| Fast_Guided_enh_luma_RT | <kbd>LUMA</kbd> | 细节增强 |
| Fast_Guided_enh_rgb_RT | <kbd>MAIN</kbd> | 细节增强 |
| Fast_Guided_smth_luma_RT | <kbd>LUMA</kbd> | 细节平滑 |
| Fast_Guided_smth_rgb_RT | <kbd>MAIN</kbd> | 细节平滑 |
| Fast_Guided_smth_lite | <kbd>LUMA</kbd> <kbd>RGB</kbd> | 细节平滑 | AN3223 的简化版 |

### ^LUT [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/LUT)

> 非族。仅表示把所有调色用的类lut归于此条目下。

|||||
|-|-|-|-|
| FGCine_freebdl_RT | <kbd>MAIN</kbd> | 适合真人电影 | |
| FGCine_freebdl_fin_RT | <kbd>OUTPUT</kbd> | | 支持HDR |
| Krell_pinkgirl_RT | <kbd>MAIN</kbd> | 粉红糖水风格 | |
| Krell_pinkgirl_fin_RT | <kbd>OUTPUT</kbd> | | 支持HDR |

### MagicKernel [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/MagicKernel)

魔术核重采样算法。  
支持任意放大与缩小，优于传统的lanczos3算法。

|||||
|-|-|-|-|
| Magic_Kernel_Classic | <kbd>MAIN</kbd> | 2011年的初版算法 | |
| Magic_Kernel_Sharp2013 | <kbd>MAIN</kbd> | | |
| Magic_Kernel_Sharp2015 | <kbd>MAIN</kbd> | | |
| Magic_Kernel_Sharp2015_lut | <kbd>MAIN</kbd> | | 加速版 |

### mirror [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/mirror)

镜像

|||||
|-|-|-|-|
| mirror_RT | <kbd>OUTPUT</kbd> | 局部镜像 |
| mirror_sp_RT | <kbd>MAIN</kbd> | 竖屏视频的特殊镜像 | 仅适合与 [`--keepaspect=no`](https://mpv.io/manual/master/#options-keepaspect) 一起使用 |
| mirror_fill_sp_RT | <kbd>MAIN</kbd> | 竖屏视频的背景镜像填充 | 仅适合与 [`--keepaspect=no`](https://mpv.io/manual/master/#options-keepaspect) 一起使用 |

### MWSR [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/MWSR)

MoonlightWeb Super Resolution 一种极速缩放算法

|||||
|-|-|-|-|
| MWSR_up_RT | <kbd>MAIN</kbd> | 放大 | 触发的起始倍率 1.0 |
| MWSR_up_luma_RT | <kbd>LUMA</kbd> | 放大（luma平面） | 触发的起始倍率 1.0 |
| MWSR_down_RT | <kbd>MAIN</kbd> | 缩小到目标尺寸 |
| MWSR_down_luma_RT | <kbd>LUMA</kbd> | 缩小到目标尺寸（luma平面） |

### nlmeans [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/nlmeans)

一种高质量的降噪算法

变体质量由低到高排序（性能需求相反） `_s` `_fast` `无`  
变体 `_temporal` 利用了前帧参考  

|||||
|-|-|-|-|
| nlmeans | <kbd>LUMA</kbd> <kbd>CHROMA</kbd> | 降噪 | AN3223版 |
| nlmeans_luma_RT | <kbd>LUMA</kbd> | 降噪 | AN3223版 |
| | | |
| knlm_lite_RT | <kbd>LUMA</kbd> | 降噪 | 轻量化实现 |
| knlm2_RT | <kbd>LUMA</kbd> | 降噪 |
| | | |
| knl_pro_luma_RT | <kbd>LUMA</kbd> | 降噪 | 类BM3D式 |
| knl_pro_rgb_RT | <kbd>MAIN</kbd> | 降噪 | 类BM3D式 |

### NV [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/NV)

上采样+锐化算法

|||||
|-|-|-|-|
| NVScaler_luma_RT | <kbd>LUMA</kbd> | 放大（luma平面） | 触发的起始倍率 1.0 |
| NVScaler_RT | <kbd>MAIN</kbd> | 放大 | 触发的起始倍率 1.0 |
| NVSharpen_luma_RT | <kbd>LUMA</kbd> | 锐化（luma平面） | 不建议和 NVScaler 一起使用 |
| NVSharpen_RT | <kbd>MAIN</kbd> | 锐化 | 不建议和 NVScaler 一起使用 |
| NVSharpen_scl_RT | <kbd>SCALED</kbd> | 锐化 | 不建议和 NVScaler 一起使用 |

### ^Pixel-art [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/Pixel-art)

>非族。仅表示把部分像素艺术的处理算法归于此条目下。

|||||
|-|-|-|-|
| hqx_lite_RT | <kbd>MAIN</kbd> | 放大用户指定的倍率 | 限制的最大输出分辨率为8192x8192 |
| hqx_x2 | <kbd>MAIN</kbd> | 放大2倍 | 限制的最大输出分辨率为8192x8192 |
| hqx_x3 | <kbd>MAIN</kbd> | 放大3倍 | 限制的最大输出分辨率为8192x8192 |
| hqx_x4 | <kbd>MAIN</kbd> | 放大4倍 | 限制的最大输出分辨率为8192x8192 |
| MMPX | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.0 |
| OmniScale_RT | <kbd>MAIN</kbd> | 上采样 | 触发的起始倍率 1.0 |
| pixellate_RT | <kbd>MAIN</kbd> | 上采样 | 双职能（也可实现马赛克化） |
| superxbr | <kbd>LUMA</kbd> | 放大2倍 |
| superxbr_rgb | <kbd>MAIN</kbd> | 放大2倍 |
| superxbr_yuv | <kbd>NATIVE</kbd> | 放大2倍 |

### ^plane [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/plane)

通道/平面相关工具

|||||
|-|-|-|-|
| plane_block_RT | <kbd>LUMA</kbd> 或 <kbd>CHROMA</kbd> | 屏蔽通道 |
| plane_split_RT | <kbd>NATIVE</kbd> 或 <kbd>MAINPRESUB</kbd> | 屏蔽通道+四宫格对比 |
| plane_splitV2_RT | <kbd>SCALED</kbd> 或 <kbd>OUTPUT</kbd> | 屏蔽通道+四宫格对比 |
| plane_shift_yuv_RT | <kbd>NATIVE</kbd> | YUV平面偏移 |
| plane_shift_rgb_RT | <kbd>MAINPRESUB</kbd> | RGB平面偏移 |

### QCOM [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/QCOM)

Snapdragon™ Game Super Resolution 简称SGSR。边缘感知锐化式的放大算法；  
SGEDS提取了SGSR中的锐化权重核心，使其可以搭配mpv的任意 `--scale` 进行锐化。  
QucikSRNet 极简的CNN超分。

|||||
|-|-|-|-|
| QCOM_quicksrnet_small_x1p5 | <kbd>MAIN</kbd> | 放大1.5倍 | 触发的起始倍率 1.0 |
| QCOM_quicksrnet_small_x2 | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
|||||
| QCOM_SGSR_RT | <kbd>MAIN</kbd> | 上采样 |
| QCOM_SGSR_RT | <kbd>MAIN</kbd> | 上采样 |
| QCOM_SGSR_luma_RT | <kbd>LUMA</kbd> | 上采样（luma平面） |
| QCOM_SGEDS_ms_RT | <kbd>POSTKERNEL</kbd> | 给 `--scale` 附加锐化 | 单边变形时可能无效 |
| kSGEDS_RT | <kbd>SCALED</kbd> | 锐化 |

### RAISR [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/RAISR)

Rapid and Accurate Image Super Resolution
谷歌提出的一种超分算法

`ravu` 由开发者 bjin 创建，是原版的修改。  
Intel版同样在原版算法上有所改进。

变体质量由低到高排序（性能需求相反） `_r2` `_r3` `_r4`  
变体中涉及放大固定倍率 2x 3x 4x 的关联触发的起始倍率分别为 1.2 2.2 3.2  
变体 `_lite` 进一步降低性能需求  
变体 `_ar` 带自抗振铃  
变体 `_pc` 为特调（倾向未知）

|||||
|-|-|-|-|
| Intel_RAISR_x1p5_highres | <kbd>LUMA</kbd> | 放大1.5倍 | 触发的起始倍率 1.0 |
| Intel_RAISR_x2_highres | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
|||||
| ravu_3x_r2 | <kbd>LUMA</kbd> | 放大3倍 | 触发的起始倍率 2.2 |
| ravu_3x_r2_rgb | <kbd>MAIN</kbd> | 放大3倍 | 触发的起始倍率 2.2 |
| ravu_3x_r2_yuv | <kbd>NATIVE</kbd> | 放大3倍 | 触发的起始倍率 2.2 |
| ravu_zoom_ar_r2 | <kbd>LUMA</kbd> | 放大 | 触发的起始倍率 1.0 |
| ravu_zoom_r2_chroma | <kbd>CHROMA</kbd> | 色度还原 |

### SESR [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/SESR)

ARM 的高效超分算法 Super-Efficient Super Resolution

较大的计算着色器，初次加载需要一定的预编译等待时间（程序可能会暂时冻结）。

|||||
|-|-|-|-|
| ARM_SESR_M5_QAT_int8 | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |

### SPAN [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/SPAN)

基于SPAN（Swift Parameter-free Attention Network）及其衍生架构的超分算法

超巨型的像素计算混合着色器，初次加载需要一定的预编译等待时间（程序可能会暂时冻结）。  

|||||
|-|-|-|-|
| k7plus_modernAnime_FHD_x2 | <kbd>MAIN</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |
| the_database_AnimeJaNaiV3d1_Perf_x2 | <kbd>MAIN</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |
| the_database_AnimeJaNaiV3d1_Sharp_Perf_x2 | <kbd>MAIN</kbd> | 放大2倍（仅适合2D动画） | 触发的起始倍率 1.2 |

>[!Note]
>>不建议在超过720p的片源上使用 `the_database_AnimeJaNaiV3d1` 系列模型（当前实现的性能严重不足）

### ^SSim [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/SSim)

>非族。基于SSim感知强化相关的算法合集

|||||
|-|-|-|-|
| kSSIM_dscale_luma | <kbd>LUMA</kbd> | 缩小到目标尺寸 |
| kSSIM_dscale_rgb | <kbd>MAIN</kbd> | 缩小到目标尺寸 |
| kSSIM_dscale_md | <kbd>POSTKERNEL</kbd> | mpv原生dscale优化 | 特殊，仅适合和 `--dscale` 一起使用 |
| kSSIM_upscale_luma_RT | <kbd>LUMA</kbd> | 放大到目标尺寸 |
| kSSIM_upscale_rgb_RT | <kbd>MAIN</kbd> | 放大到目标尺寸 |
| kSSIM_upscale_ms_RT | <kbd>POSTKERNEL</kbd> | mpv原生scale优化 | 特殊，仅适合和 `--scale` 一起使用 |

>[!Caution]
>>变体 `luma` 不太匹配和其它用户着色器一同使用的场景。  
>>变体 `ms` 须要固定mpv参数 `--linear-upscaling=no --sigmoid-upscaling=yes`

### ^USM [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/USM)

>非族。仅表示所有基于 Unsharp/Sharp Mask 计算的锐化/模糊类

|||||
|-|-|-|-|
| GEGL_unsharp_mask_luma_RT | <kbd>LUMA</kbd> | 锐化/模糊（luma平面） |
| GEGL_unsharp_mask_RT | <kbd>MAIN</kbd> | 锐化/模糊 |
| GEGL_unsharp_mask_scl_RT | <kbd>SCALED</kbd> | 锐化/模糊 |
| LumaSharpen_RT | <kbd>LUMA</kbd> | 锐化亮度平面 |
| minblur_usm | <kbd>LUMA</kbd> | 锐化亮度平面 |
| unsharp_RT | <kbd>SCALED</kbd> | 锐化/模糊 |
| sharpen_complexV2_RT | <kbd>SCALED</kbd> | unsharp_RT 的锐化部分的改进版本 |
| unsharp_masking_RT | <kbd>SCALED</kbd> | 锐化/模糊 |

### WarpSharp [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/WarpSharp)

线条粗细调节

|||||
|-|-|-|-|
| aWarpSharp2_RT | <kbd>LUMA</kbd> | 主要设计用于动漫的线条边缘，可达成变相的锐化或模糊效果 |
| aWarpSharp3_RT | <kbd>LUMA</kbd> | 同上 |
| kwarpline_RT | <kbd>LUMA</kbd> | 同上 |

### WebSR [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/WebSR)

基于Anime4K架构的仅适合2D动画的超分算法

变体质量由低到高排序（性能需求相反） `_XS` `_S` `_M` `_L`

|||||
|-|-|-|-|
| WebSR_CNN_XS_x2 | <kbd>MAIN</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
| WebSR_CNN_S_x2 | <kbd>MAIN</kbd> | 同上 |
| WebSR_CNN_M_x2 | <kbd>MAIN</kbd> | 同上 |
| WebSR_CNN_L_x2 | <kbd>MAIN</kbd> | 同上 |

### ^ETC [🔗](https://github.com/hooke007/mpv_PlayKit/tree/main/portable_config/shaders/ETC)

>非族。未分类合集

|||||
|-|-|-|-|
| darkside_RT | <kbd>OUTPUT</kbd> | 晕影化 |
| denoise_gaussian_RT | <kbd>MAIN</kbd> | 高斯模糊式降噪 |
| fast_gaussian_blur_RT | <kbd>MAIN</kbd> | 高斯模糊 |
| FineDehalo_lite_RT | <kbd>LUMA</kbd> | 去晕轮 |
| FineSharp_RT | <kbd>LUMA</kbd> | 基于亮度的锐化 | 对片源的挑剔性高，要求较高的纯净度和密集纹理处不太锐利 |
| harmony_RT | <kbd>OUTPUT</kbd> | 和谐指定区域 |
| harmony_3LP_RT | <kbd>OUTPUT</kbd> | 和谐一至三块区域 |
| kantiring_ms_RT | <kbd>POSTKERNEL</kbd> | 抗振铃 |
| kBFDN_RT | <kbd>LUMA</kbd> | 亮度平面的双边滤波降噪 |
| kCCD_RT | <kbd>MAIN</kbd> | 摄像机色彩降噪 |
| kgrain_ada_RT | <kbd>LUMA</kbd> | 自适应生成胶片颗粒或数字噪声 |
| kGrainFactory_RT | <kbd>LUMA</kbd> | 仿胶片颗粒 |
| PixelClipper_RT | <kbd>POSTKERNEL</kbd> | 抗振铃 |
| TsubaUP | <kbd>LUMA</kbd> | 放大2倍 | 触发的起始倍率 1.2 |
