# WebGL Solar System

[English](#english) | [简体中文](#简体中文)

## Preview / 效果预览

![Solar system scene 1](img/1.png)

![Solar system scene 2](img/2.png)

## English

An interactive 3D solar system simulation built with JavaScript and WebGL. The project demonstrates real-time rendering, Blinn–Phong lighting, texture mapping, time-based orbital motion, and interactive camera controls.

### Features

- Real-time solar system rendering with WebGL
- Blinn–Phong lighting with ambient, diffuse, and specular components
- An emissive Sun that also acts as the point light source for the planets
- Texture-mapped celestial bodies, including Saturn's rings
- Time-based orbital motion with configurable radii and angular speeds
- Interactive camera rotation and zoom

### Tech Stack

- JavaScript
- WebGL
- HTML

No package installation or build step is required.

### Project Structure

- `Source/` — Scene initialization, shaders, models, textures, rendering, and orbit calculations
- `Common/` — Shared WebGL utilities
- `lib/` — Third-party matrix and WebGL helper libraries
- `img/` — Project screenshots

### Run Locally

Run a static HTTP server from the repository root. For example:

```bash
python -m http.server 8000
```

Then open the following URL in a WebGL-compatible browser:

```text
http://localhost:8000/Source/MultiJointModel.html
```

A local HTTP server is recommended because the scene loads texture images through relative paths.

### Controls

- **Left / Right Arrow:** Rotate the camera in the XZ plane
- **Up / Down Arrow:** Rotate the camera in the XY plane
- **X / Z:** Rotate the camera in the YZ plane
- **Mouse Wheel:** Zoom in and out

---

## 简体中文

基于 JavaScript 与 WebGL 的交互式三维太阳系模拟项目，涵盖实时渲染、Blinn–Phong 光照、纹理映射、基于时间的轨道运动与摄像机交互。

### 项目功能

- 使用 WebGL 实时渲染太阳系场景
- 通过环境光、漫反射和镜面反射实现 Blinn–Phong 光照
- 太阳采用自发光效果，同时作为其他行星的点光源
- 为天体表面及土星环添加纹理映射
- 根据时间计算行星公转位置，支持独立设置轨道半径和角速度
- 支持摄像机旋转与缩放交互

### 技术栈

- JavaScript
- WebGL
- HTML

项目无需安装依赖，也不需要额外构建。

### 项目结构

- `Source/` — 场景初始化、着色器、模型、纹理、绘制与轨道计算
- `Common/` — 通用 WebGL 工具
- `lib/` — 第三方矩阵计算与 WebGL 辅助库
- `img/` — 项目截图

### 本地运行

在仓库根目录启动静态 HTTP 服务，例如：

```bash
python -m http.server 8000
```

随后使用支持 WebGL 的浏览器访问：

```text
http://localhost:8000/Source/MultiJointModel.html
```

场景会通过相对路径加载纹理图片，因此建议通过本地 HTTP 服务运行，而不是直接打开 HTML 文件。

### 操作方式

- **左右方向键：** 在 XZ 平面内旋转摄像机
- **上下方向键：** 在 XY 平面内旋转摄像机
- **X / Z 键：** 在 YZ 平面内旋转摄像机
- **鼠标滚轮：** 拉近或拉远视角
