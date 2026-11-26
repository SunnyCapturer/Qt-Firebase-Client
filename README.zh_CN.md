# Qt-Firebase-Client

[![Qt](https://img.shields.io/badge/Qt-5-41CD52?logo=qt&logoColor=white)](https://www.qt.io/)
[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Firebase](https://img.shields.io/badge/Firebase-C%2B%2B%20SDK-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/download/cpp)
[![CMake](https://img.shields.io/badge/build-CMake-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)

[English](README.md) | **简体中文**

一个 Qt Widgets 示例程序：链接 **Firebase C++ SDK**，并在 `main()` 中创建 `firebase::App`，也就是给桌面 Qt 客户端接入 Firebase（尤其是 Google Analytics）的最小可用起点。

## 做了什么

- **在界面之前初始化 Firebase** — `main()` 调用 `firebase::App::Create()`，由它从工作目录读取平台配置文件（`GoogleService-Info.plist`、`google-services-desktop.json` 或 `google-services.json`），随后才显示窗口。
- **按可运行的方式链接桌面 SDK** — 从 `tripartite/firebase/libs/windows/VS2019/MD/<x86|x64>/Release` 取 `firebase_analytics.lib` 与 `firebase_app.lib`，链接顺序为 analytics 在前、app 在后，这是实际能跑通的顺序。
- **区分位数** — CMake 脚本检测 32/64 位并选择对应的 Firebase 库目录，同一工程可分别构建 Win32 与 x64。
- **头文件已随仓库提供** — `tripartite/firebase/include` 内含完整 SDK 头文件（`app.h`、`analytics.h`、`auth.h`、`firestore.h` 等），因此只需再补预编译库。
- **保留 `AppOptions` 写法** — 用 `api_key` / `app_id` / `project_id` 直接初始化的另一种方式以 `#if 0` 保留，供无法附带配置文件的场景参考。

## 配置步骤

1. 下载桌面版 [Firebase C++ SDK](https://firebase.google.com/download/cpp)（VS2019、MD 运行时）并解压。
2. 把其中的 `include` 与 `libs` 复制到 `tripartite/firebase/` 下；头文件本仓库已有，实际只需 `libs`。
3. 在 Firebase 控制台创建自己的项目，把生成的 `google-services-desktop.json`（或 `GoogleService-Info.plist`）放到可执行文件能找到的位置。
4. 编译运行；在 `main.cpp` 中取消注释 `firebase::analytics::Initialize(app)` 即可开启统计会话。

## 构建

```bash
./build.bat                                   # Visual Studio 2022，Win32
# 或
cmake -S . -B build -G "Visual Studio 17 2022" -A Win32
cmake --build build --config Release
```

依赖：CMake ≥ 3.5、Qt 5 或 Qt 6（Widgets、Network）、支持 C++17 的编译器，以及上文所述的 Firebase C++ 桌面库。可执行文件输出到 `bin/`。

## 说明

本仓库是一个脚手架：它验证了在 Qt 中链接并初始化该 SDK 的可行性，具体的事件上报留给接入方自行实现。请勿沿用示例中的 Firebase 项目标识，务必换成自己的项目，且配置文件不要提交到版本库。

## 相关链接

- [Firebase C++ 接入指南](https://firebase.google.com/docs/cpp/setup)
- 相关项目：[qt-designer-custom-widgets](https://github.com/SunnyCapturer/qt-designer-custom-widgets) — Sunny 控件库
