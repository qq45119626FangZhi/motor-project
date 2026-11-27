# motor-project

一套基于 STM32 的步进电机丝杆远程运动控制系统。系统由 **电机控制板**、**网关板**、**上位机控制台（Android / H5）** 和运行在电脑上的 **MQTT Broker** 组成：控制台与网关通过 Broker 中转 MQTT 消息，网关与电机板通过 CAN 通信，并结合编码器实现位置闭环校验与状态上报。

本 README 重点介绍 `01-motor-control`、`01-motor-gateway` 以及 `Android / H5` 控制台；`02-*` 系列为对应的 CANopen 版本。

---

## 1. 系统总览

```text
Android App / H5 页面
        │  发布 console_to_gateway / 订阅 gateway_to_console
        ▼
电脑上的 MQTT Broker
        │  订阅 console_to_gateway / 发布 gateway_to_console
        ▼
STM32F103C8T6 网关 + W5500
        │  CAN
        ▼
STM32F407ZGT6 电机控制板
        │  PWM / 编码器 / 限位
        ▼
57SM110 步进电机 + 丝杆
```

> 电脑上的 MQTT Broker 只负责消息转发，不参与运动控制逻辑。网关使用 TCP `1883` 连接 Broker，H5 页面使用 WebSocket `8083` 连接 Broker，Android 原生页面可通过界面配置 Broker 地址和端口。

控制流程：

1. 控制台连接电脑上的 MQTT Broker，发布目标距离和速度到 `console_to_gateway`；
2. Broker 将指令转发给已订阅该主题的网关；
3. 网关解析 JSON，将参数打包为 CAN 帧发给电机板；
4. 电机板完成加减速运动规划，输出 PWM 脉冲驱动电机；
5. 编码器采集实际位置，限位开关用于回零/保护；
6. 电机板通过 CAN 上报当前距离和运行状态；
7. 网关将状态封装为 JSON，发布到 `gateway_to_console`；
8. Broker 将状态转发给控制台，控制台更新界面显示。

机械结构参考：

<img width="242" height="182" alt="motor structure" src="https://github.com/user-attachments/assets/96238463-16b4-4c0d-820e-d65f10f8925a" />

主要电机参数：

| 项目 | 参数 |
| --- | --- |
| 型号 | 57SM110 步进电机 |
| 电流 | 2.5 A |
| 输出力矩 | 1.2 N·m |
| 机身长度 | 76 mm |
| 出轴长度 / 轴径 | 19 mm / 8 mm |
| 出线方式 | 二相四线：A+ 黑、A- 绿、B+ 红、B- 蓝 |
| 编码器 | 1000 线增量式光电编码器，AB 相 |
| 推荐转速 | 1 ~ 200 RPM，最高 600 RPM（超过 200 RPM 扭矩下降） |
| 丝杆换算 | 电机 1 圈对应约 8 mm 直线位移（代码中 `BASE_STEP = 1600`） |

---

## 2. 目录结构

| 路径 | 说明 |
| --- | --- |
| `01-motor-control/` | 电机控制板工程，STM32F407ZGT6，HAL 库，裸机运行 |
| `01-motor-gateway/` | 网关板工程，STM32F103C8T6，HAL + FreeRTOS + W5500 |
| `02-motor-control-canopen/` | 电机控制板 CANopen 版本，集成 CANopenNode |
| `02-motor-gateway-canopen/` | 网关板 CANopen 版本，集成 CANopenNode |
| `android-motor_console_stepper/` | Android 原生 MQTT 控制台，并内置一份 H5 页面 |
| `h5-motor_console_stepper.html` | 独立 HTML 控制台，可直接在浏览器打开 |
| `LICENSE` | 许可证 |

每个 STM32 工程大致包含：

- `Core/`：STM32CubeMX 生成的时钟、外设初始化和中断文件；
- `*.ioc`：STM32CubeMX 工程配置文件；
- `MDK-ARM/`：Keil MDK 工程、启动文件及业务源码；
- `MDK-ARM/Source/App/`：应用层；
- `MDK-ARM/Source/Com/`：公共层，如延时、DWT、cJSON；
- `MDK-ARM/Source/Dri/`：驱动层，如 I2C；
- `MDK-ARM/Source/Int/`：硬件接口层，如 CAN、MOTOR、ENCODER、MQTT、W5500；
- `MDK-ARM/thirdpart/`：第三方组件，如 FreeRTOS。

---

## 3. `01-motor-control`：电机控制板

### 3.1 基本信息

- MCU：STM32F407ZGT6
- 开发方式：STM32CubeMX + HAL 库 + Keil MDK
- 工程入口：`01-motor-control/Core/Src/main.c` → `App_main()`
- Keil 工程：`01-motor-control/MDK-ARM/motor-control.uvprojx`

### 3.2 主要外设

| 外设 | 用途 |
| --- | --- |
| TIM2 | PWM 输出，驱动步进电机脉冲 |
| TIM1 | 编码器 AB 相计数 |
| TIM3 | 周期性定时任务，用于位置/速度校验 |
| CAN1 | 与网关板通信，ID：Motor `1001`，Gateway `1002` |
| USART5 | 调试日志输出 |
| GPIO / EXTI | 按键、电机方向、使能、光电限位、编码器 Z 相中断 |

### 3.3 业务模块

`MDK-ARM/Source/` 采用四层结构：

- **驱动层 `Dri/`**：`Dri_I2C`，提供底层 I2C 访问；
- **公共层 `Com/`**：`Com_Delay`、`Com_DWT`，提供微秒级延时；
- **接口层 `Int/`**：
  - `Int_CAN`：CAN 收发封装；
  - `Int_Encoder`：编码器计数；
  - `Int_Key`：按键扫描；
  - `Int_Motor`：电机运动控制核心；
- **应用层 `App/`**：`App_Main.c`，完成初始化、按键扫描和周期刷新。

### 3.4 运动控制能力

`Int_Motor` 提供以下运动模式：

- `Int_Motor_Start_By_Revolution()`：按圈运动；
- `Int_Motor_Start_By_Homing()`：回零；
- `Int_Motor_Start_By_Point()`：点动；
- 远程模式：通过 CAN 接收距离和速度后启动；
- `Int_Motor_Refresh()`：周期检查 CAN 指令并上报电机状态。

内部维护 `MotorAttr` 状态结构，包含当前步数、目标步数、加减速步数、方向、状态、初始速度、目标速度和当前速度。运动过程中结合定时器中断完成加减速规划，并使用编码器数据做位置校验。

### 3.5 CAN 数据格式

网关下发控制帧为 4 字节：

```text
[data0] 目标距离高 8 位
[data1] 目标距离低 8 位
[data2] 最大速度高 8 位
[data3] 最大速度低 8 位
```

电机板上报状态帧同样为 4 字节：

```text
[data0] 当前距离高 8 位
[data1] 当前距离低 8 位
[data2] 固定为 0
[data3] 1 = 运行中，2 = 停止
```

---

## 4. `01-motor-gateway`：电机网关

### 4.1 基本信息

- MCU：STM32F103C8T6
- 开发方式：STM32CubeMX + HAL 库 + FreeRTOS + Keil MDK
- 工程入口：`01-motor-gateway/Core/Src/main.c` → `App_Main()`
- Keil 工程：`01-motor-gateway/MDK-ARM/motor-gateway.uvprojx`

### 4.2 主要外设与组件

| 模块 | 用途 |
| --- | --- |
| CAN | 与电机控制板交换运动指令和状态 |
| SPI + W5500 | 有线以太网通信 |
| MQTT Client | 基于 W5500 socket 实现 MQTT 发布/订阅 |
| cJSON | JSON 指令解析和状态封装 |
| FreeRTOS | 多任务调度、二值信号量同步 |

### 4.3 FreeRTOS 任务

`App_Main.c` 创建 3 个同优先级任务：

| 任务 | 说明 |
| --- | --- |
| `mqtt_task` | 初始化 W5500/MQTT，循环调用 `MQTTYield` 接收消息 |
| `gateway_to_motor_task` | 收到 MQTT 指令后，将距离和速度打包为 CAN 帧下发 |
| `motor_to_gateway_task` | 等待 CAN 回传数据，将距离和状态封装为 JSON 发布 |

两个二值信号量用于任务同步：

- `mqtt_semaphore_handle`：通知“有新的控制指令”；
- `can_semaphore_handle`：通知“开始等待电机回传状态”。

### 4.4 MQTT 配置

网关默认参数位于 `MDK-ARM/Source/Int/MQTT/Int_MQTT.c`：

| 参数 | 默认值 |
| --- | --- |
| Broker IP | `192.168.45.48` |
| Broker Port | `1883` |
| 接收主题 | `console_to_gateway` |
| 发布主题 | `gateway_to_console` |
| Client ID | `mqtt_fz` |

其中 Broker IP 应填写电脑上运行 MQTT 服务器的网卡 IP；网关、Android 设备和浏览器需要能访问该地址。

下发指令 JSON：

```json
{
  "target_distance": 100,
  "max_speed": 2000
}
```

- `target_distance`：目标距离，单位 mm；
- `max_speed`：最大速度，单位 sps（步/秒）。

上报状态 JSON：

```json
{
  "cur_distance": 100,
  "motor_status": "on"
}
```

- `cur_distance`：已行进距离，单位 mm；
- `motor_status`：`on` 表示运行中，`off` 表示已停止。

---

## 5. `02-*` CANopen 版本

`02-motor-control-canopen/` 和 `02-motor-gateway-canopen/` 是在 `01-*` 基础上引入 CANopenNode 协议栈的版本：

- 电机控制板侧使用 `Int_CAN_OPEN` 对接 CANopen 对象字典和 PDO/SDO；
- 网关侧新增 `canopen_task`，当前工程中 MQTT 相关任务默认被注释；
- 目录 `MDK-ARM/Thirdpart/CANopenNode/` 存放 CANopenNode 协议栈源码。

如果需要了解基础通信与运动控制流程，建议先阅读 `01-*` 工程，再对照 `02-*` 中的 CANopen 实现。

---

## 6. Android 控制台

工程路径：`android-motor_console_stepper/`

### 6.1 工程说明

- Android 原生页面，使用 Java 编写；
- MQTT 客户端基于  `org.eclipse.paho.client.mqttv3:1.2.5`；
- 支持配置 Broker 地址、端口、目标距离和速度；
- 负责订阅网关状态并在界面显示“已行进距离”和电机运行状态；
- 内置 `app/src/main/assets/motor_console_stepper.html`，与根目录 H5 页面功能基本一致。

主要源码：

| 文件 | 说明 |
| --- | --- |
| `app/src/main/java/com/example/motor_demo/MainActivity.java` | 界面交互、MQTT 回调、状态显示 |
| `app/src/main/java/com/example/motor_demo/MqttManager.java` | MQTT 连接、订阅、发布和断线回调封装 |
| `app/src/main/res/layout/activity_main.xml` | 主界面布局 |
| `app/src/main/AndroidManifest.xml` | 网络权限与 cleartext 流量配置 |

### 6.2 默认主题

| 方向 | 主题 |
| --- | --- |
| 控制台 → 网关 | `console_to_gateway` |
| 网关 → 控制台 | `gateway_to_console` |

### 6.3 注意

当前 `MainActivity.java` 中原生页面发布的 JSON 为：
发布的指令与网关协议一致：
```json
{
  "motor_status": "on",
  "target_distance": 100,
  "max_speed": 2000
}
```

---

## 7. H5 控制台

文件：`h5-motor_console_stepper.html`

- 单文件 HTML，依赖 CDN 上的 `mqtt.js`；
- 通过 WebSocket 连接 MQTT Broker，默认端口 `8083`；
- 可配置 Broker 地址以及上行/下行主题；
- 支持设置前进距离、最大速度，并显示已行进距离和运行状态；
- 根目录版本默认地址为 `127.0.0.1`，Android assets 内版本默认地址为 `192.168.191.1`，可按实际网络修改。

H5 发布的指令与网关协议一致：

```json
{
  "motor_status": "on",
  "target_distance": 100,
  "max_speed": 2000
}
```

使用时需要 MQTT Broker 同时开启 WebSocket 监听（默认 `8083`），网关侧使用 TCP `1883`。

---

## 8. 打开与构建

### STM32 工程

1. 使用 STM32CubeMX 打开对应目录下的 `*.ioc` 文件查看/修改外设配置；
2. 使用 Keil MDK 打开：
   - `01-motor-control/MDK-ARM/motor-control.uvprojx`
   - `01-motor-gateway/MDK-ARM/motor-gateway.uvprojx`
3. 编译并分别烧录到电机控制板和网关板。

### Android 工程

1. 使用 Android Studio 打开 `android-motor_console_stepper/`；
2. 根据环境下载/配置 Gradle 9.5.0；
3. 编译安装到 Android 设备，确保设备可访问 MQTT Broker。

### H5 页面

直接用浏览器打开 `h5-motor_console_stepper.html`，或使用任意静态 Web 服务器托管；随后填写 Broker 地址和主题并连接。
