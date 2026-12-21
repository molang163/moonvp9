# moonvp9

用纯 MoonBit 实现 VP9 视频解码，目标是在 Native、WebAssembly 和 JavaScript 上得到完全一致的画面。解码核心不通过 FFI 调用外部编解码库。

**当前进度**　项目刚初始化，尚不能解码视频。

第一步计划从 IVF 文件中取出 VP9 Profile 0 关键帧，还原成 8 位 YUV 4:2:0 数据。关键帧可以独立解码，便于先验证单帧的每一步计算。

验证时，用 FFmpeg 生成样本，用 libvpx 的 `vpxdec` 生成参考结果。逐帧比较 Y、U、V 三个平面的所有字节，记录 MD5，出现差异时报告首个不一致的帧、平面和像素坐标。

## English

moonvp9 aims to decode VP9 in pure MoonBit without FFI on native, WebAssembly and JavaScript targets. **This repository is at the setup stage. It cannot decode video yet.**

The first milestone is to reconstruct independent VP9 Profile 0 keyframes from IVF files as 8-bit YUV 4:2:0. The planned test harness will generate samples with FFmpeg, compare each plane byte for byte against libvpx’s `vpxdec`, and record per-frame MD5 digests.

## 本地检查 / Local checks

安装 [MoonBit](https://www.moonbitlang.com/download/) 后，在仓库根目录运行以下命令。
With the MoonBit toolchain installed, run these commands from the repository root.

```sh
moon check --deny-warn
moon fmt --check
moon info
git diff --exit-code -- '*.mbti'
moon test --target all
```

## 参考资料 / References

- [VP9 bitstream specification · The WebM Project](https://www.webmproject.org/vp9/)
- [libvpx reference implementation](https://chromium.googlesource.com/webm/libvpx/)

[Apache-2.0](LICENSE)
