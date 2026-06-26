# 图片压缩软件
基于 TinyPNG Api 的图片压缩软件，可安装直接运行，无需依赖任何第三方包及库。

日常开发经常会用到 [tinypng.org](https://tinypng.org/) 图片批量压缩，TinyPNG 平均压缩率能达到 60%，肉眼能观察到的画质损失微乎其微，对页面加载提速及体验、节省用户流量、缩小程序包有很大帮助。

> 本仓库为 **macOS Apple Silicon (arm64) 原生编译版本**，基于原 [yongplus/tinypng](https://github.com/yongplus/tinypng) 项目适配 Qt6 + macOS arm64 工具链。

## 下载

| 平台 | 架构 | 下载 |
| --- | --- | --- |
| macOS | Apple Silicon (arm64) | [VsTinypng-macos-arm64.zip](./release/VsTinypng-macos-arm64.zip) |
| Windows | x64 | [原项目 Release](https://github.com/yongplus/tinypng/releases/tag/1.0.1) |

### macOS arm64 安装说明

1. 下载 `VsTinypng-macos-arm64.zip` 并解压，得到 `VsTinypng.app`；
2. 首次打开时，macOS 可能提示"无法验证开发者"或"已损坏"。在终端执行以下命令移除隔离属性：
   ```bash
   xattr -dr com.apple.quarantine /path/to/VsTinypng.app
   ```
3. 双击 `VsTinypng.app` 即可运行，已内置 Qt6 运行时，无需额外安装依赖。

### Screenshots
 
<img src="./assets/Screenshot3.png" width="600px" />  
<img src="./assets/Screenshot1.png" width="600px" />
<img src="./assets/Screenshot2.png" width="600px" />  

##### MacOS版  

<img src="./assets/mac2.jpeg" width="600px" />
<img src="./assets/mac1.jpeg" width="600px" />

## 配置

由于 TinyPNG 服务器在国外，国内访问较慢，如果你有国外代理可配置为其加速。

**2021/08/11 新增免 key 模式，现在可以无需申请 key。（原有的 KEY 模式同时保留）**

### Usage

There are two ways to add files:

1. Click the button at the top-left to choose one or more files or a folder;  
2. For a more convenient and efficient option, it is recommended to drag and drop the objects directly into the table area of the window;  
3. Use shortcut keys associated with the buttons, for example: press Ctrl+O to add an object, Ctrl+S to start a task;  
4. Double-click any row in the table to preview the picture associated with that row in the system's image previewer;    
5. You can delete rows either by right-clicking on any of them or by selecting the rows and pressing the Del key.    

Remark: If the object you add is a folder, the software will automatically list all the image files contained within that folder recursively.

### Comparisons
以下是对电商项目的商品详情页图片压缩测试数据，无论是页面大小还是访问速度的提升都很显著  
![截图](https://github.com/yongplus/tinypng/blob/master/assets/compared.png?raw=true)  

## 从源码编译 (macOS arm64)

本仓库已在 macOS 26 + Xcode 26 + Qt 6.7.3 环境下完成 arm64 原生编译，关键改动说明：

### 依赖
- **Qt 6.7.3** (clang_64, universal2)：可通过 [aqtinstall](https://github.com/miurahr/aqtinstall) 快速安装
  ```bash
  pip install aqtinstall
  aqt install-qt mac desktop 6.7.3 clang_64 -O /path/to/qt
  ```
- **Xcode Command Line Tools** (含 macOS SDK)

### 编译步骤
```bash
# 1. 用 qmake 生成 arm64 Makefile
/path/to/qt/6.7.3/macos/bin/qmake tinypng/VsTinypng.pro \
  -spec macx-clang \
  CONFIG+=release \
  QMAKE_MACOSX_DEPLOYMENT_TARGET=11.0 \
  QMAKE_APPLE_DEVICE_ARCHS=arm64

# 2. 编译
make -j$(sysctl -n hw.ncpu)

# 3. 打包 Qt 依赖到 .app（生成自包含应用）
/path/to/qt/6.7.3/macos/bin/macdeployqt VsTinypng.app
```

### 针对 macOS 26 SDK 的适配改动
| 文件 | 问题 | 修复 |
| --- | --- | --- |
| `VsTinypng.pro` | Qt6.7.3 `qyieldcpu.h` 中 `__yield` 隐式声明被 macOS 26 SDK 当 error | 加 `QMAKE_CXXFLAGS += -Wno-error=implicit-function-declaration -Wno-error` |
| `VsTinypng.pro` | `c++11` 标准 | 升级为 `c++17` |
| `VsTinypng.pro` | `.ui` 文件未列全 | 补全 `MyOverlay.ui`、`MyTableView.ui` |
| `TableModel.cpp` | `QLocale` 未包含 | 加 `#include <QLocale>` |
| `Console.cpp` | `QContextMenuEvent::globalPosition()` 不存在 | 改用 `globalPos()` |
| `Dispatcher.cpp` | `QString::sprintf` 在 Qt6 已移除 | 改用 `QString::asprintf` |
| `MyTableView.cpp` | `QSysInfo::WV_WINDOWS10` 为 Windows 专属 | 简化为 `if (true)` |
| 链接 | `framework 'AGL' not found`（macOS 26 SDK 已移除 AGL） | 从 Makefile 删除 `-framework AGL` |

## 免责声明
该仓库仅用于学习，如有商业用途，请购买官方的 pro 版：https://tinify.com/checkout/web-pro

This Repo is only for study.
