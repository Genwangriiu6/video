# YOLOv8 人物检测与骨骼绘制系统 (基于 RTSP 流)

本项目使用 YOLOv8 姿态估计模型对 RTSP 视频流进行实时人物检测与骨骼关键点绘制，并通过 FFmpeg 将处理后的视频流重新推送到 RTSP 服务器（如 EasyDarwin），支持 VLC 等播放器实时查看。

## 功能特点

- 实时读取 RTSP 视频流（支持 EasyDarwin 等 RTSP 服务器）
- 使用 YOLOv8-pose 模型进行人体检测与 17 个关键点提取
- 绘制检测框、骨骼连线、关键点
- 显示实时 FPS、检测人数等信息
- 支持保存当前帧为图片
- 将处理后的视频流通过 FFmpeg 重新推送到 RTSP 服务器
- 支持本地窗口预览

## 环境依赖

### 软件依赖

- [Python 3.8+](https://www.python.org/)
- [FFmpeg](https://ffmpeg.org/)（已包含在项目中或单独安装）
- [EasyDarwin](https://www.easydarwin.org/) 或其他 RTSP 服务器
- [VLC media player](https://www.videolan.org/vlc/)（用于播放 RTSP 流，可选）

### Python 依赖

```bash
pip install opencv-python numpy ultralytics
```

---

## **第四段：文件说明**

```markdown
## 文件说明

文件说明
|------|------|
| `videos.ipynb` | 主程序 Jupyter Notebook，包含完整代码 |
| `video.py` | 简单的灰度推流示例（可作为测试） |
| `ffmpeg.exe` | 需要放置在正确路径（可修改） |
| `yolov8n-pose.pt` | YOLOv8 姿态估计模型（首次运行自动下载） |
```

## 使用步骤

### 1. 启动 RTSP 服务器（EasyDarwin）

启动 EasyDarwin，确保 RTSP 服务运行在 `127.0.0.1:25544`，并已有一个推流源（例如摄像头或视频文件）推送到 `rtsp://127.0.0.1:25544/input`。

### 2. 修改配置（如有必要）

在代码中修改以下配置：

```python
rtsp_input_url = "rtsp://127.0.0.1:25544/input"
rtsp_output_url = "rtsp://127.0.0.1:25544/output"
FFMPEG_PATH = r'F:\Bigmodel\videospull\ffmpeg-7.0.2-full_build\bin\ffmpeg.exe'
```

jupyter notebook videos.ipynb

---

## **第六段：代码结构说明**

```markdown
## 代码结构说明

### 关键函数

- `draw_person_with_skeleton(frame, boxes, keypoints)`  
  在图像上绘制检测框、骨骼连线、关键点

### 主流程

1. 加载 YOLOv8-pose 模型
2. 打开 RTSP 输入流
3. 启动 FFmpeg 子进程用于推流
4. 循环读取帧 → YOLO 推理 → 绘制 → 写入 FFmpeg → 显示
5. 退出时释放资源

### 骨骼连接定义（COCO 格式）

支持 17 个关键点，定义了左右臂、躯干、双腿、头部等骨骼连接。
```

## 常见问题

### 1. 无法打开 RTSP 流

- 确保 EasyDarwin 已启动
- 确认输入地址正确且有视频源推流

### 2. FFmpeg 启动失败

- 检查 FFmpeg 路径是否正确
- 确认 FFmpeg 支持 RTSP 推流（建议使用完整版）

### 3. 性能较低

- 可在代码中启用跳帧处理（如每 2 帧处理 1 次）
- 如有 GPU，取消注释 `model.to('cuda')`

## 参考资源

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)
- [EasyDarwin](https://www.easydarwin.org/)
- [FFmpeg](https://ffmpeg.org/)

