# 聊天记录

## 2026-11-27

### 用户
请读取此文件夹下的目录，帮我新生成一份README文件，介绍项目。主要介绍01-xxx项目和Android\HTML。

### 助手
已梳理项目根目录及 `01-motor-control`、`01-motor-gateway`、`02-*`、`android-motor_console_stepper` 和 `h5-motor_console_stepper.html` 的结构与核心代码，并重写根目录 `README.md`。新 README 重点说明 `01-*` 电机控制板/网关板、`Android / H5` 控制台、系统链路、MQTT/CAN 协议、目录结构及构建方式。

### 用户
这里是不是少一步，电脑还配置了 MQTT 服务器？

### 助手
确认原系统链路图缺少电脑上的 MQTT Broker 中转环节。已在 `README.md` 中补充 Broker：控制台发布/订阅主题，Broker 转发给网关；网关通过 TCP 1883 连接，H5 通过 WebSocket 8083 连接，Android 原生页面可配置地址和端口。同时更新控制流程步骤和网关 MQTT 配置说明。
