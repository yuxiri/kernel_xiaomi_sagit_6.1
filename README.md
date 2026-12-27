# 小米 6（sagit）Linux 6.1 内核

Linux 6.1.177 kernel for the Xiaomi Mi 6 (sagit, MSM8998), based on the Android common kernel `android14-6.1`.

这是小米 6 移植 LineageOS 24.0 / Android 17 所用的内核。原厂内核是 4.4，这里换成了 6.1。

> [!WARNING]
> 个人移植，只在一台小米 6 上测过。刷机有风险，自己承担后果。
> 只支持 **JDI 屏幕**和**汇顶（Goodix）指纹头**：没有 LGD 屏幕和 FPC 指纹头的驱动，LGD 屏幕会黑屏。

## 文件

| 文件 | 内容 |
|---|---|
| `sagit-6.1.177.patch` | 相对 Android 通用内核的全部改动，共 445 个文件 |
| `sagit_release.config` | 正式内核用的编译配置 |
| `SAGIT-BUILD.txt` | 编译方法和编译器版本 |
| `LICENSE` | GPL-2.0 |

**完整源码**（约 134 MB，解压约 1.3 GB）太大，放不进仓库，在本仓库的 **Releases** 页面下载：`kernel-6.1-sagit-0a53d02f-source.tar.xz`。
它和“通用内核提交 `b83ca11f560a` + 上面的补丁”是同一份代码，用哪种都行。

## 主要改动

- **显示和 GPU**：JDI 面板；Adreno 540 的 KGSL 驱动
- **声音**：WCD9335 编解码器、功放、通话和蓝牙通话的声音通路
- **相机**：两个后置摄像头、前摄、对焦马达、闪光灯
- **充电和供电**：充电、电量计、USB PD、CPU 调频和电压
- **输入**：触摸屏、按键、振动马达、指纹
- **其他**：NFC、红外、传感器、基带数据通路（IPA）、UFS 速度、温控、休眠

## 编译

用完整源码：

```sh
mkdir out && cp sagit_release.config out/.config
make LLVM=1 ARCH=arm64 O=out olddefconfig
make LLVM=1 ARCH=arm64 O=out Image.gz dtbs modules
cat out/arch/arm64/boot/Image.gz out/arch/arm64/boot/dts/qcom/msm8998-xiaomi-sagit.dtb > kernel-with-dtb
```

`kernel-with-dtb` 就是 `boot.img` 里的 kernel（header 版本 0，页大小 4096）。编译器版本见 `SAGIT-BUILD.txt`。

用补丁：取得 [Android 通用内核](https://android.googlesource.com/kernel/common) 的提交 `b83ca11f560a`，执行 `git apply sagit-6.1.177.patch`，再把 `sagit_release.config` 放进源码目录，后面相同。

## 已知问题

- 待机约每小时耗电 2%，芯片还不能进入最深的睡眠。
- 主摄的光学防抖没有启用：驱动会让相机卡住。

## 许可和致谢

GPL-2.0。基于 Linux、Android 通用内核，以及 msm8998 主线移植、高通和小米公开的内核代码；各文件的作者和版权见文件开头。
仓库里没有闭源固件。