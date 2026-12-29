<div align="center">
    <h1>
        <img src="./docs/assets/moeroid.ico" alt="koe" width="50px" height="50px">
        <span style="color: #ffc000ff">live</span><span style="color: #ed7d31ff">2d</span><span style="color: #2e75b6ff">-py</span>
    </h1>
</div>

<p align="center" style="font-family: 'Roboto', sans-serif; font-size: 1em; color: #555;">
    <img title="Windows Distro" src="https://github.com/EasyLive2D/live2d-py/actions/workflows/build-windows.yml/badge.svg">
    <img title="MacOS Distro" src="https://github.com/EasyLive2D/live2d-py/actions/workflows/build-macos.yml/badge.svg">
    <img title="Linux x86_64 manylinux Distro" src="https://github.com/EasyLive2D/live2d-py/actions/workflows/build-linux-manylinux.yml/badge.svg">
    <img title="Linux ARM64 manylinux Distro" src="https://github.com/EasyLive2D/live2d-py/actions/workflows/build-linux-arm-manylinux.yml/badge.svg">
    <img title="Live2D Viewer Distro" src="https://github.com/EasyLive2D/live2d-py/actions/workflows/build-live2dviewer.yml/badge.svg">
    <br>
    <img title="Release Version" src="https://img.shields.io/github/v/release/EasyLive2D/live2d-py" alt="Docker Build Version" style="margin: 0 10px;">
    <img title="Python Version" src="https://img.shields.io/badge/python-3.11+-blue" alt="Python Version" style="margin: 0 10px;">
    <img title="CMake" src="https://img.shields.io/badge/CMake-3.26+-orange" alt="CMake" style="margin: 0 10px;">
    <img title="C++" src="https://img.shields.io/badge/C%2B%2B-20-yellow" alt="C++20" style="margin: 0 10px;">
    <img title="CsmSDK" src="https://img.shields.io/badge/CsmSDK-5--r.5-orange" alt="CsmSDK" style="margin: 0 10px;">
</p>

[中文](./README.md)

**Note: This repo does not include Live2D Cubism Core (license restriction). Download it from the [official site](https://www.live2d.com/en/sdk/download/native/) when building from source. The Framework is maintained as a fork submodule at [Arkueid/CubismNativeFramework](https://github.com/Arkueid/CubismNativeFramework).**

Load and manipulate Live2D models using pure Python instead of web engine (JavaScript).

The functionalities of Live2D Native SDK are wrapped into Python via Python C Extension.

Theoretically, Live2D models can be rendered on any OpenGL- (default) or Vulkan-based (optional) windows in Python as long as the corresponding context is properly configured.

Code example: [examples](./examples/)

Documentation：[Wiki](https://github.com/EasyLive2D/live2d-py/wiki)

[Development guide](./CONTRIBUTING.en.md) · [Code review guidelines (Chinese)](./CODE_REVIEW.md)

## Compatible UI Libraries
Theoretically compatible with all UI libraries that can use OpenGL for rendering: Pygame / PyQt5 / PySide2 / PySide6 / GLFW / pyopengltk / FreeGlut / Qfluentwidgets... An optional Vulkan backend is also available (disabled by default; initialize explicitly via `vkInit`).

## Supported Features
* **Model Loading**: **Cubism 2.1** and **Cubism 3.0** or later
* Eye tracking
* Click interaction
* Motion playback callback
* Lip-sync synchronization
* Parameter control for model parts
* Opacity control for parts
* Precise part-level click detection
* OpenGL / Vulkan dual rendering backends (Vulkan optional, OpenGL by default)

## Compatibility

### Cubism Live2D Versions

| `live2d-py`  | Supported Models       | Implementation            |
|--------------|----------------------|---------------------------|
| `live2d.Model` | Cubism 2.1 and earlier / Cubism 3.0 and later | C++ implementation: V2 is a Cubism 2.X WebSDK port, V3 wraps CubismNativeSDK |

The pure-Python `live2d.v2` has been removed; V2 models are now provided by the C++ implementation.


### Python Versions and Platforms

:white_check_mark:: available, supported, or passing

:question:: tests needed

:construction:, :x:: errors or compatibility issues need to be solved when building distributions

| Platform | Python | `live2d.Model` (Cubism 2.1 + 3.0+) | PyPI |
|----------|--------|-----------------------------------|------|
| macOS arm64 | `>=3.11` |:white_check_mark:|:white_check_mark:|
| Windows x64 | `>=3.11` |:white_check_mark:|:white_check_mark:|
| Linux x64 | `>=3.11` |:white_check_mark:|:white_check_mark:|

**Notes**:
* **Cubism 2.X models**: File formats include `XXX.moc`, `XXX.model.json`, `XXX.mtn`.
* **Cubism 3.0+ models**: File formats include `XXX.moc3`, `XXX.model3.json`, `XXX.motion3.json`.

## Installation

1. Download the corresponding `.whl` file from [Releases](https://github.com/EasyLive2D/live2d-py/releases/latest) and install it (recommended):
```shell
pip install live2d_py-0.X.X-cpXXX-cpXXX-win_amd64.whl
```

2. Install via [PyPI](https://pypi.org/project/live2d-py/)
```
pip install live2d-py
```

3. Build from source. Refer to [安装#源码构建](https://github.com/EasyLive2D/live2d-py/wiki/%E5%AE%89%E8%A3%85#%E6%BA%90%E7%A0%81%E6%9E%84%E5%BB%BA).

## Demos

### Simple Facerig

Source code: [main_facial_bind.py](./examples/main_facial_bind.py)

![面捕-期末周破防](./docs/assets/video_test.gif)

### Live2DViewer based on live2d-py C Module and Qt

![Live2DViewer](./docs/assets/live2dviewer.png)

### Multi-model rendering

Source code: [main_glfw_four_model.py](./examples/main_glfw_four_model.py)

![multi_model](./docs/assets/multi_model.png)

### Rendering with background image

Source code: [main_pygame_background.py](./examples/main_pygame_background.py)

![background](./docs/assets/background.png)

### Model transform & lipsync with wav & click test

Source code: [main_glfw.py](./examples/main_glfw.py)

![完整用例](./docs/assets/full%20demo.gif)

### Model Opacity

Source Code: [main_pyqt5_canvas_opacity.py](./examples/main_pyqt5_canvas_opacity.py)

![opacity](./docs/assets/opacity.gif)

## Contributions
Special thanks to the following users for their support and contributions to this project: [96bearli], [Ovizro], [AnyaCoder], [jahtim], [Honghe], [RobertMeow], [LUORANCHENG], [TinyKiecoo], [Barracuda72], [GuangChen2333], [makabakadot], [thynetruly], [mastwet], [KyvYang], @Mozilla88, @CooperWang0912, @minghf85

[96bearli]: https://github.com/96bearli

[Ovizro]: https://github.com/Ovizro

[AnyaCoder]: https://github.com/AnyaCoder

[jahtim]: https://github.com/jahtim

[Honghe]: https://github.com/Honghe

[RobertMeow]: https://github.com/RobertMeow

[LUORANCHENG]: https://github.com/LUORANCHENG

[TinyKiecoo]: https://github.com/TinyKiecoo

[Barracuda72]: https://github.com/Barracuda72

[GuangChen2333]: https://github.com/GuangChen2333

[makabakadot]: https://github.com/makabakadot

[thynetruly]: https://github.com/thynetruly

[mastwet]: https://github.com/mastwet

[KyvYang]: https://github.com/kyv001

Special thanks to the following repos and their contributors:

[CubismNativeSamples](https://github.com/Live2D/CubismNativeSamples) (`live2d.v3`)

[Cubism2 Web SDK](https://github.com/dylanNew/live2d) (`live2d.v2`)

[de4js](https://github.com/lelinhtinh/de4js)（`JavaScript` deobfuscation）

[JsConvert](https://github.com/JonBoynton/JSConvert) (Tool for converting `Javascript` to `Python`)

[D2Evil](https://github.com/UlyssesWu/D2Evil) (`moc` file exploration)

[facial-landmarks-for-cubism](https://github.com/adrianiainlam/facial-landmarks-for-cubism) （facerig）

[nlohmann/json](https://github.com/nlohmann/json) (v2cpp)

Live2D sources:

* [Cubism Official Sample Data](https://www.live2d.com/en/learn/sample/)
* [雅萌工作室](https://yameng.remoon.cn/studio/live2d-f/1)
* [live2d-models](https://github.com/Eikanya/Live2d-model)
* [【虚拟主播模型】 宁宁vup化！](https://www.bilibili.com/video/BV1s7411d7y9)
