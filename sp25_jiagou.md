# sp_vision_25 代码结构详解

> 本文档面向第一次阅读本项目的同学，按“整体架构 → 数据流 → 各模块 → 关键算法 → 配置文件 → 阅读顺序”组织。
> 代码中的详细注释与本文档配套：每个文件顶部有文件说明，类/函数/成员变量均有中文注释。

---

## 1. 项目是什么

本项目是 **RoboMaster 2025 赛季同济大学 SuperPower 战队**开源的视觉算法工程，运行在机器人车载小电脑（Ubuntu 22.04）上，负责三件事：

| 功能 | 英文/代号 | 说明 |
| --- | --- | --- |
| 自瞄 | `auto_aim` | 识别敌方装甲板 → 估计整车运动状态 → 预测弹道 → 控制云台追踪并决策开火 |
| 打符 | `auto_buff` | 识别能量机关（大小符）扇叶 → 拟合旋转规律 → 预测并瞄准 |
| 全向感知 | `omniperception` | 哨兵用多路 USB 相机环视，主相机丢失目标时接管，并通过 ROS2 与导航交互 |

设计上的三个关键词：

1. **无 ROS 依赖**：自瞄主流程只用 OpenCV/Eigen/fmt/spdlog/yaml-cpp/OpenVINO/TinyMPC；ROS2 仅在哨兵程序里可选编译。
2. **分层解耦**：工具层 `tools` → 硬件抽象层 `io` → 功能层 `tasks` → 应用层 `src`。算法不直接碰硬件，硬件不包含业务逻辑。
3. **一个程序跑完所有功能**：相机/串口是独占资源，因此每个兵种只有一个 `main`（`src/*.cpp`），通过下位机发来的模式切换到自瞄/打符分支，而不是启动多个进程。

---

## 2. 技术栈与依赖

| 依赖 | 用途 |
| --- | --- |
| C++17 / CMake ≥ 3.16 | 构建 |
| OpenCV | 图像处理、`solvePnP`/`projectPoints`、视频读写 |
| Eigen3 | 矩阵、四元数、EKF/MPC 计算 |
| OpenVINO 2024.6 | YOLOv5/v8/v11 与字符分类网络推理（CPU/GPU） |
| TinyMPC | 自瞄轨迹规划（线性 MPC 求解器，单次求解 < 1 ms） |
| Ceres | 打符 Solver 中的非线性优化（部分版本使用） |
| fmt / spdlog | 格式化输出与日志 |
| yaml-cpp / nlohmann-json | 配置读取 / PlotJuggler 曲线数据 |
| SocketCAN / serial | 与下位机 C 板、云台通信 |
| ROS2（可选） | 哨兵与导航通信（`sp_msgs`） |

---

## 3. 目录结构总览

```text
sp_vision_25/
├── CMakeLists.txt          # 顶层构建：定义所有可执行目标
├── readme.md               # 战队官方说明（理论、成绩、部署）
├── PROJECT_CODE_GUIDE.md   # 本文档
├── assets/                 # 模型文件（yolo11.xml、yolov8.xml、yolov5.xml）、demo 素材
├── configs/                # 每台机器人一份 YAML（步兵/哨兵/无人机/调试）
├── tools/                  # ① 工具层：数学、EKF、弹道、日志、绘图、录制、CRC……
├── io/                     # ② 硬件抽象层：相机、C 板、云台、IMU、CAN、ROS2
├── tasks/                  # ③ 功能层
│   ├── auto_aim/           #    自瞄（识别→解算→跟踪→决策→开火）
│   ├── auto_buff/          #    打符
│   └── omniperception/     #    全向感知
├── src/                    # ④ 应用层：各兵种的 main()
├── calibration/            # 相机内参标定、手眼标定、数据采集
├── tests/                  # 各模块独立测试程序（不参与正式运行）
└── .vscode/                # 开发环境配置
```

---

## 4. 分层架构

```text
┌──────────────────────────────────────────────────────────────┐
│ 应用层 src/                                                   │
│   standard / mt_standard / standard_mpc / sentry / uav ...   │
│   职责：组装对象、决定线程模型、按模式分发                        │
└───────────────▲──────────────────────────────▲───────────────┘
                │ 调用                          │ 调用
┌───────────────┴──────────────┐  ┌────────────┴───────────────┐
│ 功能层 tasks/auto_aim        │  │ 功能层 tasks/auto_buff     │
│  detector → solver → tracker │  │  detector → solver →       │
│  → aimer/planner → shooter   │  │  target(EKF) → aimer       │
│ tasks/omniperception         │  └────────────────────────────┘
│  多相机检测 + 目标优先级决策    │
└───────────────▲──────────────┘
                │ 使用
┌───────────────┴──────────────────────────────────────────────┐
│ 硬件抽象层 io/                                                │
│   Camera(HikRobot/MindVision) / USBCamera / CBoard(CAN)      │
│   Gimbal(串口) / DM_IMU / ROS2                                │
└───────────────▲──────────────────────────────────────────────┘
                │ 使用
┌───────────────┴──────────────────────────────────────────────┐
│ 工具层 tools/                                                 │
│   math_tools / trajectory / EKF / img_tools / logger /       │
│   plotter / recorder / crc / pid / yaml / 线程安全容器……       │
└──────────────────────────────────────────────────────────────┘
```

**依赖方向永远是自上而下**：`tools` 不知道 `io`，`io` 不知道 `tasks`，`tasks` 不知道具体是哪个兵种。这样换兵种只需换 `src/` 里的 main，换硬件只需换 `io/` 实现。

---

## 5. 核心数据流

### 5.1 单线程自瞄（`src/standard.cpp`）

这是最基础、最适合入门的一条链路：

```text
相机线程（Camera::read 内部驱动）
   │  img + 图像采集时间戳 t
   ▼
cboard.imu_at(t - 1ms)
   │  查 C 板 IMU 四元数，按时间戳做 SLERP 插值，得到与图像同一时刻的云台姿态
   ▼
solver.set_R_gimbal2world(q)
   │  把 IMU 绝对姿态转成“云台→世界”旋转矩阵
   ▼
yolo.detect(img)
   │  神经网络输出四角点 + 类别 → Armor 列表
   ▼
tracker.track(armors, t)
   │  1) 过滤敌方颜色  2) 状态机检测/跟踪/暂丢  3) EKF 估计整车状态
   │  输出 Target（旋转中心、yaw、角速度、半径、高度差……）
   ▼
aimer.aim(targets, t, bullet_speed)
   │  预测未来位置 → 选择最佳装甲板 → 迭代弹道飞行时间 → 输出 yaw/pitch
   ▼
cboard.send(command)
      CAN 帧：control / shoot / yaw / pitch / horizon_distance
```

> 时间对齐是本项目最关键的一环：图像时间戳是“曝光完成时刻”，而云台姿态要取同一时刻的值，否则高速旋转时会产生几十毫弧度误差。`imu_at(t - 1ms)` 中的 1 ms 是经验补偿。

### 5.2 多线程自瞄（`src/mt_standard.cpp`）

```text
线程 A：相机读取 + 检测器 push
    camera.read → MultiThreadDetector.push(img, t)
        └─ OpenVINO 异步推理队列（最多 16 帧），推理完再 pop
线程 B：主循环
    debug_pop() 取 (img, armors, t) → Solver → Tracker
    → CommandGener.push(targets, t, bullet_speed, gimbal_pos)
线程 C：CommandGener 内部线程
    取最新一帧输入 → Aimer/Planner 计算 → CBoard.send
```

这样识别（耗时高、可并行）与决策/发送（要求低延迟）解耦，避免“等神经网络”导致云台指令抖动。

### 5.3 哨兵（`src/sentry.cpp`）

```text
主相机 Camera → YOLO → Tracker ──► 有目标：Aimer 自瞄
   │                                   │
   │ 丢失                              ▼
   └─► Decider.decide(主相机 + 2 路 USB 环视相机) → Command
                                          │
ROS2：订阅导航的敌方无敌状态/指定目标     ▼
      发布目标信息 target_info        Shooter → CBoard.send
```

### 5.4 打符（`src/auto_buff_debug.cpp` 等）

```text
Buff_Detector：YOLO11_BUFF 识别扇叶关键点
   → PowerRune（扇叶中心、角度、类型）
   → Solver：PnP 解算能量机关在世界系的位置/朝向
   → SmallTarget / BigTarget：EKF 拟合旋转相位（大符额外用 RANSAC 正弦拟合转速）
   → Aimer：预测 predict_time 后的扇叶角度 → 弹道解算 → 开火间隔控制
```

---

## 6. 坐标系与数学约定

理解代码前必须先统一符号，项目中所有旋转矩阵都记为 `R_A2B`（把 A 坐标系下的向量变到 B 坐标系）。

| 坐标系 | 含义 | 代码中的字段 |
| --- | --- | --- |
| 像素系 | 图像 `(u, v)`，单位 px | `Armor::points` |
| 相机系 | 光心为原点，Z 向前，X 向右，Y 向下 | `xyz_in_camera` |
| 云台系 | 云台关节为原点，随云台转动 | `xyz_in_gimbal` |
| IMU body | C 板 IMU 安装坐标系 | 由四元数描述 |
| 世界系 | 以开机时 IMU 绝对角为基准的惯性系，Z 向上 | `xyz_in_world` |
| 装甲板系 | 装甲板中心为原点，法向为 X | 由 PnP 求出 |

关键变换：

```text
R_gimbal2world = R_gimbal2imubodyᵀ · R_imubody2imuabs(q) · R_gimbal2imubody
xyz_in_gimbal  = R_camera2gimbal · xyz_in_camera + t_camera2gimbal
xyz_in_world   = R_gimbal2world · xyz_in_gimbal
```

这些矩阵全部来自 `configs/*.yaml` 的标定结果（`R_camera2gimbal`、`t_camera2gimbal`、`R_gimbal2imubody`），由 `calibration/` 下的程序生成。

**角度约定**：
- `yaw`：绕世界 Z 轴，逆时针为正，范围限制在 `(-π, π]`（`tools::limit_rad`）。
- `pitch`：抬头为正的是 `tools::Trajectory::pitch`；下发到 C 板/云台的 `pitch` 取负（世界系下抬头为负）。
- `ypd`：球坐标 `yaw, pitch, distance`，`tools::xyz2ypd` 负责转换。

---

## 7. 各模块详解

### 7.1 工具层 `tools/`

| 文件 | 作用 |
| --- | --- |
| `math_tools.*` | `limit_rad` 角度归一化、四元数/旋转矩阵↔欧拉角、`xyz2ypd` 及雅可比、时间差、向量夹角 |
| `trajectory.*` | 忽略空气阻力的弹道解算：输入初速、水平距离、高度差，输出飞行时间与抬头角 |
| `extended_kalman_filter.*` | 通用 EKF：支持自定义状态加法 `x_add`（用于角度卷绕）与观测减法 `z_subtract`，带 NIS 卡方检验统计 |
| `img_tools.*` | 画点/画文字等调试绘制 |
| `logger.*` | 全局 spdlog 日志器（同时输出到终端与文件） |
| `plotter.*` | 通过 UDP 把 JSON 发给 PlotJuggler，实时画曲线 |
| `recorder.*` | 后台线程录制“时间戳 + 四元数 + 视频”，用于赛后复现 |
| `exiter.*` | 捕获 Ctrl+C / SIGINT，让主循环优雅退出 |
| `crc.*` | CRC8/CRC16，串口/裁判系统协议校验 |
| `pid.*` | 通用 PID（带角度模式，可选） |
| `ransac_sine_fitter.*` | RANSAC 拟合正弦 `A·sin(ωt+φ)+C`，打大符时估计转速 |
| `thread_safe_queue.hpp` | 生产者-消费者队列，队满可丢弃或回调 |
| `thread_pool.hpp` | 线程池 + `OrderedQueue`（按帧号有序输出，防止多相机乱序） |
| `yaml.hpp` | 带错误提示的 YAML 读取封装 |

### 7.2 硬件抽象层 `io/`

| 文件 | 作用 |
| --- | --- |
| `camera.*` | 相机工厂：按 `camera_name` 创建 HikRobot 或 MindVision；统一 `read(img, timestamp)` 接口 |
| `hikrobot/` | 海康工业相机 SDK 封装（MV-CS016-10UC），内部取流线程 + 时间戳 |
| `mindvision/` | 迈德威视相机 SDK 封装 |
| `usbcamera/` | 普通 USB 摄像头（V4L2/OpenCV），带自动重连守护线程；哨兵环视使用 |
| `cboard.*` | 下位机 C 板：CAN 收 IMU 四元数/弹速/模式，发云台控制指令；`imu_at()` 做时间插值 |
| `gimbal/` | 串口云台协议（`SP` 帧头 + CRC16），可发 yaw/pitch 及前馈速度、加速度（用于计算力矩控制） |
| `dm_imu/` | 达妙 IMU 串口驱动（备用姿态源） |
| `socketcan.hpp` | Linux SocketCAN 封装：epoll + 接收线程 + 断线守护重连 |
| `command.hpp` | `io::Command`：模块间统一的控制指令结构 |
| `ros2/` | 哨兵专用：订阅 `sp_msgs`、向导航发布目标信息 |

### 7.3 自瞄功能层 `tasks/auto_aim/`

#### 7.3.1 数据结构

- `armor.hpp/.cpp`：`Lightbar`（灯条）与 `Armor`（装甲板）。包含颜色、编号、大小、四角点、置信度、以及解算后的 `xyz/ypr`。两套构造函数分别对应**传统灯条配对**与**神经网络关键点**。
- `target.hpp/.cpp`：整车目标。核心是一个 11 维 EKF：

```text
x = [x, vx, y, vy, z, vz, a, w, r, l, h]
     └──── 旋转中心位置/速度 ────┘ │  │  │  │  └ h: z2 - z1（高低装甲板高度差）
                                   │  │  │  └──── l: r2 - r1（大小半径差）
                                   │  │  └─────── r: 装甲板到旋转中心半径
                                   │  └────────── w: yaw 角速度
                                   └───────────── a: 0 号装甲板 yaw 角
```

观测 `z = [yaw, pitch, distance, armor_yaw]`（球坐标 + 装甲板朝向）。`h_armor_xyz()` 根据 id 推出每块装甲板的位置；4 块装甲板时 id=1/3 使用 `r+l`、`z+h`（大小装甲板交替）。

- `tracker.hpp/.cpp`：状态机 `lost → detecting → tracking → temp_lost → lost`。连续检测到 `min_detect_count` 帧才进入跟踪；短暂丢失超过 `max_temp_lost_count` 才真正丢失（前哨站阈值不同）。还带发散检测与 NIS 收敛检测。

#### 7.3.2 识别器

- `detector.*`：传统方法。二值化 → 找灯条轮廓 → 几何筛选 → 两两配对 → 图案分类（`Classifier`）。也包含 ROI、PCA 角点修正。
- `yolo.hpp/.cpp`：神经网络识别器的**工厂 + 统一接口**，按配置里的 `yolo_name` 选择具体实现。
- `yolos/yolov5.*`、`yolov8.*`、`yolo11.*`：三种网络的前处理、OpenVINO 推理、后处理（解码关键点、NMS、构造 `Armor`）。
- `classifier.*`：传统流程里对装甲板数字图案做分类。
- `voter.*`：对多帧分类结果投票，抑制误识别。

#### 7.3.3 位姿解算 `solver.*`

1. 用装甲板实际尺寸构造 3D 点（大装甲板宽 230 mm、小装甲板 135 mm、灯条长 56 mm）。
2. `cv::solvePnP(..., SOLVEPNP_IPPE)` 求相机系位姿。
3. 通过标定矩阵变到云台系、世界系。
4. **yaw 优化**：PnP 对远距离/小目标 yaw 很敏感（经常翻转 180°）。`optimize_yaw()` 在 ±70° 范围以 1° 步长搜索，选重投影误差最小的 yaw。平衡步兵因 pitch 假设不成立而跳过。

#### 7.3.4 决策器：两条路线

**A. 经典决策 `aimer.*`（`standard.cpp` 使用）**

- `choose_aim_point()`：小陀螺（|w| > `decision_speed`）时选择“正在转入视野”的装甲板；低速时选择离图像中心最近的、可射击的装甲板，并用锁定模式避免两块 45° 装甲板来回切换。
- 迭代求解飞行时间：先按当前瞄准点算弹道 → 得到 `fly_time` → 预测 `t + fly_time` 时刻目标位置 → 重算弹道，最多 10 次，收敛阈值 1 ms。
- 输出 `yaw = atan2(y, x) + yaw_offset`、`pitch = -(traj.pitch + pitch_offset)`。

**B. 轨迹规划 `planner/`（MPC，`standard_mpc.cpp` / `*_mpc` 使用）**

- `DT = 0.01 s`，`HORIZON = 100`（前后各 0.5 s），状态 `[角度, 角速度]`，控制量 `[角加速度]`。
- `get_trajectory()` 生成参考轨迹：包含“过去 0.5 s + 当前 + 未来 0.5 s”的 yaw/pitch 序列及其差分速度。
- 分别用两个 TinyMPC 求解器跟踪 yaw/pitch，约束为云台最大加速度 `max_yaw_acc` / `max_pitch_acc`。
- 取第 `HALF_HORIZON` 个点作为当前指令，并把 `yaw_vel/pitch_vel/yaw_acc/pitch_acc` 作为前馈一起下发。
- **开火判据**：比较 `HALF_HORIZON + 2`（约 20 ms 后，对应开火延迟）处“规划轨迹”与“射击轨迹”的误差，小于 `fire_thresh` 才开火。

#### 7.3.5 开火 `shooter.*`

经典路线使用：距离 > `judge_distance` 用 `second_tolerance`，否则用 `first_tolerance`；同时检查指令是否突变（防止装甲板切换瞬间误开火）以及云台是否已跟上指令。

#### 7.3.6 多线程与全向感知协作

- `multithread/mt_detector.*`：检测线程 + 异步推理队列。
- `multithread/commandgener.*`：决策线程，只保留最新输入，避免积压。
- 哨兵中 `tracker.track(detection_queue, ...)` 重载会融合环视相机的检测结果，并在更高优先级目标出现时切换。

### 7.4 打符 `tasks/auto_buff/`

| 文件 | 作用 |
| --- | --- |
| `buff_type.*` | `FanBlade`（扇叶）、`PowerRune`（能量机关），枚举大小符/扇叶状态/跟踪状态 |
| `yolo11_buff.*` | 打符专用 YOLO11 推理（关键点检测） |
| `buff_detector.*` | 检测 + 跟踪状态（TRACK/TEM_LOSE/LOSE），丢失时沿用上一帧 |
| `buff_solver.*` | 能量机关 PnP 解算（5 个扇叶的世界坐标） |
| `buff_target.*` | `SmallTarget`（匀速旋转）与 `BigTarget`（正弦变速）的 EKF |
| `buff_predict.hpp` | 早期版本的预测器（保留） |
| `buff_aimer.*` | 预测扇叶角度、弹道解算、开火间隔与换叶保护 |

### 7.5 全向感知 `tasks/omniperception/`

| 文件 | 作用 |
| --- | --- |
| `detection.hpp` | `DetectionResult`：一帧多相机检测结果 + 时间戳 + 相对主相机的角度偏移 |
| `perceptron.*` | 4 路 USB 相机并行推理线程，结果进队列 |
| `decider.*` | 目标过滤、优先级排序（`mode1/mode2` 两套策略）、无敌状态过滤、通过环视相机定位目标相对角度，最终给出云台指令 |

---

## 8. 可执行目标一览

### 8.1 应用层（`src/`）

| 可执行文件 | 用途 |
| --- | --- |
| `standard` | 步兵/英雄单线程自瞄 |
| `standard_mpc` | 同上，决策器换成 MPC 轨迹规划 |
| `mt_standard` | 多线程自瞄 + 打符（检测/决策分线程） |
| `mt_auto_aim_debug` | 多线程自瞄调试 |
| `auto_aim_debug_mpc` | 自瞄 MPC 调试（离线/录制视频） |
| `auto_buff_debug` | 打符调试（普通决策） |
| `auto_buff_debug_mpc` | 打符调试（MPC） |
| `sentry` | 哨兵：自瞄 + 全向感知 + ROS2 |
| `sentry_bp` | 哨兵备份版本 |
| `sentry_debug` | 哨兵调试 |
| `sentry_multithread` | 哨兵多线程版 |
| `uav` / `uav_debug` | 无人机自瞄 |

### 8.2 测试程序（`tests/`）

| 可执行文件 | 验证内容 |
| --- | --- |
| `auto_aim_test` | 用录制视频跑通自瞄全流程 |
| `auto_buff_test` | 用录制视频跑通打符 |
| `camera_test` / `camera_thread_test` | 工业相机取流/线程 |
| `camera_detect_test` / `usbcamera_detect_test` | 相机 + 识别器联调 |
| `detector_video_test` | 识别器离线视频测试 |
| `cboard_test` / `gimbal_test` / `fire_test` | C 板、云台、发射机构通信 |
| `gimbal_response_test` | 云台阶跃响应/系统辨识 |
| `dm_test` | 达妙 IMU |
| `handeye_test` | 手眼标定结果验证 |
| `minimum_vision_system` | 最小视觉系统（相机→识别→解算→跟踪） |
| `multi_usbcamera_test` | 多 USB 相机 |
| `planner_test` / `planner_test_offline` | 规划器实车/离线测试 |
| `publish_test` / `subscribe_test` / `topic_loop_test` | ROS2 话题 |
| `usbcamera_test` | USB 相机 |

### 8.3 标定（`calibration/`）

| 可执行文件 | 用途 |
| --- | --- |
| `capture` | 采集标定图像 |
| `calibrate_camera` | 相机内参 + 畸变标定 |
| `calibrate_handeye` | 手眼标定（相机→云台） |
| `calibrate_robotworld_handeye` | 手眼标定并同时求标定板在世界系位置 |
| `split_video` | 视频拆帧 |

---

## 9. 配置文件 `configs/*.yaml`

一份配置对应一台机器人，字段分组如下：

| 分组 | 关键字段 | 含义 |
| --- | --- | --- |
| 识别 | `enemy_color`, `yolo_name`, `*_model_path`, `device`, `min_confidence`, `use_traditional` | 敌方颜色、网络类型、模型、CPU/GPU 推理、置信度阈值 |
| ROI | `roi`, `use_roi` | 只识别画面中一块区域，降低耗时 |
| 传统识别 | `threshold`, `max_angle_error`, `min_lightbar_ratio`, `max_armor_ratio` ... | 二值化阈值与灯条/装甲板几何筛选 |
| Tracker | `min_detect_count`, `max_temp_lost_count`, `outpost_max_temp_lost_count` | 状态机门限 |
| Aimer | `yaw_offset`, `pitch_offset`, `comming_angle`, `leaving_angle`, `decision_speed`, `*_delay_time` | 枪口补偿、小陀螺选板角度、高低速延迟 |
| Shooter | `first_tolerance`, `second_tolerance`, `judge_distance`, `auto_fire` | 近/远距离开火容差 |
| 相机 | `camera_name`, `exposure_ms`, `gain`, `gamma`, `vid_pid` | 曝光、增益、设备号 |
| 标定 | `R_gimbal2imubody`, `camera_matrix`, `distort_coeffs`, `R_camera2gimbal`, `t_camera2gimbal` | 内参、畸变、安装外参 |
| C 板 | `quaternion_canid`, `bullet_speed_canid`, `send_canid`, `can_interface` | CAN 报文 ID 与网卡 |
| 云台 | `com_port`, `yaw_kp/kd`, `pitch_kp/kd` | 串口与（可选）控制参数 |
| Planner | `fire_thresh`, `max_yaw_acc`, `max_pitch_acc`, `Q_*`, `R_*` | 开火阈值、加速度约束、MPC 权重 |
| 打符 | `detect.*`, `fire_gap_time`, `predict_time` | 图像预处理参数、开火间隔、预测时间 |

---

## 10. 建议阅读顺序

1. `readme.md` 第 3、4 章：先理解“轨迹视角下的自瞄理论”。
2. `io/command.hpp`、`tasks/auto_aim/armor.hpp`、`tools/math_tools.hpp`：建立数据结构与坐标约定。
3. `src/standard.cpp`：看一条完整链路如何串起来。
4. `tasks/auto_aim/detector.*` 或 `yolos/yolov5.*`：识别。
5. `tasks/auto_aim/solver.cpp`：PnP 与 yaw 优化。
6. `tasks/auto_aim/target.cpp` + `tracker.cpp`：EKF 与状态机。
7. `tasks/auto_aim/aimer.cpp`：经典决策；再读 `planner/planner.cpp`：MPC 决策。
8. `tasks/auto_buff/`、`tasks/omniperception/`：另外两个功能。
9. `calibration/` + `tests/`：标定与单模块验证。

---

## 11. 本次注释的范围与约定

- 已为以下**第一方源码**添加详细中文注释：`tools/`、`io/`（不含第三方 SDK 头文件与 `io/serial` 库）、`tasks/auto_aim/`（含 `planner/`；`planner/tinympc` 仅加说明性注释）、`tasks/auto_buff/`、`tasks/omniperception/`、`src/`、`calibration/`、`tests/`。
- **不修改任何业务逻辑**：只新增注释，不改动变量名、数值、语句顺序与格式。
- 第三方/供应商代码（`io/hikrobot/include/`、`io/mindvision/include/`、`io/serial/`、`tasks/auto_aim/planner/tinympc/`）保留原样或只加文件级说明，避免污染上游代码。
- 注释约定：
  - 文件头：`@file` + 用途 + 所属模块 + 输入/输出 + 关键流程。
  - 函数：`@brief` / `@param` / `@return` / `@note`。
  - 成员变量：行尾注释说明含义与单位。
  - 数学公式、矩阵维度、坐标变换、魔法数字：逐段说明。
