# 用户滤镜

>[!Important]
>>旧版文档 [《音视频滤镜》](https://hooke007.github.io/unofficial/mpv_filters.html) 还没过时，完全可用。

## 使用

运行时操作见[Wiki的CMD分页](https://github.com/hooke007/mpv_PlayKit/wiki/2_CMD)

## 常用大类

### [format](https://mpv.io/manual/master/#video-filters-format)

mpv的原生格式转换滤镜。一些有用的案例可参见[《实用向的滤镜》](https://github.com/hooke007/mpv_PlayKit/discussions/120)

### [FFmpeg](https://mpv.io/manual/master/#video-filters-lavfi)

来自FFmpeg的libavfilter滤镜群。一些有用的案例可参见[《实用向的滤镜》](https://github.com/hooke007/mpv_PlayKit/discussions/120)

### [d3d11vpp](https://mpv.io/manual/master/#video-filters-d3d11vpp)

只能在 `--gpu-api=d3d11` 条件下使用的滤镜（最好辅以 `--hwdec=d3d11va` ）。  
它允许你利用现代化的显卡功能，比如[《RTX Video Super Resolution》](https://github.com/hooke007/mpv_PlayKit/discussions/286)

### Vapoursynth

>旧版的小文档[《在mpv中使用VapourSynth滤镜》](https://github.com/hooke007/mpv_PlayKit/discussions/66)是完整的从零开始的教程，但不适合快速上手；  
>随着依赖的更新，该文档也没有及时跟进存在过时和错误，故不再推荐。

需要额外部署前置的特殊滤镜，我做了一个封装器以简化使用，参见[Wiki的K7sfunc分页](https://github.com/hooke007/mpv_PlayKit/wiki/3_K7sfunc)  

>[!Note]
>K7sfunc简化的主体是脚本编写部分，它仍然需要不少查阅文档的操作才能愉快玩耍VS滤镜。  
>因此在它的基础上，我还进一步做了mpv脚本，让一般的mpv用户以熟悉的和最简单的方式来体验VS滤镜的个别功能。参见[《K7F ZEN 禅》](https://github.com/hooke007/mpv_PlayKit/discussions/574)

