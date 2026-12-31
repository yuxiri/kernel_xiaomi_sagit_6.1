# 小米 6（sagit）Linux 6.1 内核

Linux 6.1.196 kernel for the Xiaomi Mi 6 (sagit, MSM8998), based on the Android common kernel `android14-6.1-lts`.

你好呀，欢迎来到这里。

这是小米 6 移植 LineageOS 24.0 / Android 17 所用的内核。原厂内核是 4.4，这里换成了 6.1。
它已经是一台有些年头的手机了……可我还是想让它，再多看一看新的风景。

> [!WARNING]
> 有些话要先说清楚：这是个人移植，只在一台小米 6 上测过。刷机有风险，要自己承担后果，请想好了再动手。
> 只支持 **JDI 屏幕**和**汇顶（Goodix）指纹头**：没有 FPC 指纹头的驱动；LGD 屏幕（TD4322）的驱动已经写好，但还没有在真机上试过，请不要勉强。

## 这里有什么

| 文件 | 内容 |
|---|---|
| `sagit-6.1.196.patch` | 相对 Android 通用内核的全部改动，共 465 个文件 |
| `sagit_release.config` | 正式内核用的编译配置 |
| `SAGIT-BUILD.txt` | 编译方法和编译器版本 |
| `LICENSE` | GPL-2.0 |

**完整源码**（约 134 MB，解压约 1.3 GB）太大，放不进仓库，在本仓库的 **Releases** 页面下载：`kernel-6.1-sagit-f71d8b00-source.tar.xz`。
它和“通用内核提交 `f7576cf5aecb` + 上面的补丁”是同一份代码，选你顺手的那种就好。

## 主要改动

一点一点，把它们重新点亮：

- **显示和 GPU**：JDI 面板，LGD 面板（未经真机测试）；Adreno 540 的 KGSL 驱动
- **声音**：WCD9335 编解码器、功放、通话和蓝牙通话的声音通路
- **相机**：两个后置摄像头、前摄、对焦马达、光学防抖、闪光灯
- **充电和供电**：充电、电量计、USB PD、CPU 调频和电压
- **输入**：触摸屏、按键、振动马达、指纹
- **其他**：NFC、红外、传感器、基带数据通路（IPA）、UFS 速度、温控、深度休眠、熄屏时由 Wi-Fi 固件找网

## 编译

想亲手试试的话，跟着下面做就可以。用完整源码：

```sh
mkdir out && cp sagit_release.config out/.config
make LLVM=1 ARCH=arm64 O=out olddefconfig
make LLVM=1 ARCH=arm64 O=out Image.gz dtbs modules
cat out/arch/arm64/boot/Image.gz out/arch/arm64/boot/dts/qcom/msm8998-xiaomi-sagit.dtb > kernel-with-dtb
```

`kernel-with-dtb` 就是 `boot.img` 里的 kernel（header 版本 0，页大小 4096）。编译器版本见 `SAGIT-BUILD.txt`。

用补丁：取得 [Android 通用内核](https://android.googlesource.com/kernel/common) 的提交 `f7576cf5aecb`，执行 `git apply sagit-6.1.196.patch`，再把 `sagit_release.config` 放进源码目录，后面相同。

## 已知问题

还有些没能做好的地方，不想瞒着你：

- 芯片已经能进入最深的睡眠，但整夜的待机耗电还没有测过。
- 相机的 I2C 控制器偶尔有一条命令超时，会自动重试，多等 0.1 秒。

## 许可和致谢

能走到这里，靠的是很多人留下的光。谢谢他们。

GPL-2.0。各文件的作者和版权见文件开头。

- [Linux](https://www.kernel.org/) 和 [Android 通用内核](https://android.googlesource.com/kernel/common)
- [msm8998-mainline](https://gitlab.com/msm8998-mainline/linux)：主线移植的基础。其中的驱动作者有 AngeloGioacchino Del Regno、Konrad Dybcio、Casey Connolly、Stephan Gerhold、Jami Kettunen 等
- [高通 / CodeLinaro](https://git.codelinaro.org/)：KGSL 显卡驱动
- NXP / Goodix：TFA98xx 功放驱动
- [小米 MiCode](https://github.com/MiCode/Xiaomi_Kernel_OpenSource) 和 [LineageOS](https://github.com/LineageOS/android_kernel_xiaomi_msm8998)：公开的 4.4 内核，很多硬件参数从这里查到
- postmarketOS：基带反复重启的解决办法

如果漏掉了谁，请告诉我，我会补上。
仓库里没有闭源固件。

如果它在你手里也重新亮了起来，那就太好了。