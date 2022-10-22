参见 原懒人包 [《系列手册 04》](https://hooke007.github.io/mpv-lazy/mpv_lazy_d04.html)

## Q_无法区分不同cscale的差异

[`--cscale`](https://mpv.io/manual/master/#options-cscale)

一般视频看不出来？正常，首先人眼对亮度平面的敏感度远高于色度平面；其次，因为你没有特殊的母源作为参考。  
[chroma-444.png](https://github.com/hooke007/mpv-lazy/blob/main/Temp/IMG/chroma-444.png) 当基准， [chroma-420.jpg](https://github.com/hooke007/mpv-lazy/blob/main/Temp/IMG/chroma-420.jpg) 是经过预处理的色度半采样成品，分别打开多个mpv空窗口，分别拖入进行对比。

在开始比较前，需要做以下准备：  
- 在 **mpv.conf** 中设置 `image-display-duration=inf` 防止1秒读图后自动关闭
- 在 **input.conf** 中添加以下这行代码，就可以在运行时使用快捷键快速切换色度升频的算法，即时观看差异。  
`Ctrl+c   cycle-values cscale "bilinear" "spline36" "sinc" "lanczos" "jinc" "bicubic" "catmull_rom"`  
不嫌烦的话，也可以在运行时调出控制台console，输入例如 `set cscale ewa_lanczos` 的命令手动切换某个算法  
（当然也别忘了和可能是目前最好的色度升频着色器 [KrigBilateral](https://github.com/hooke007/MPV_lazy/blob/main/portable_config/shaders/KrigBilateral.glsl) 作对比）

我的简单测试结果 —— 从左上到右下分别是：无损源 bilinear catmull_rom KrigBilateral  
在这个极端特例下KrigBilateral几乎完美的还原了损失的色彩，但在实际影片中的绝大多数场景下，除了nearest外几乎很难感知差异。  
（所以在资源有限的情况下不要浪费性能在cscale上）  
<img src="https://github.com/hooke007/mpv-lazy/blob/main/Temp/IMG/chroma-diff.png" width="800">


