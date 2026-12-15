# magixx259

**Robotics · Embedded Systems · AI for Engineering**

我关注机器人电控、嵌入式系统和 AI 在工程设计中的应用。这里记录一些可以在电脑上复现的实验，从手腕转动如何变成鼠标位移，到电机控制程序如何处理异常反馈。

[![MC02 有线体感鼠标的完整外壳与内部剖视渲染图](https://raw.githubusercontent.com/magixx259/STM32-IMU-AirMouse/main/CAD/output/preview.png)](https://github.com/magixx259/STM32-IMU-AirMouse)

### 选一个问题，跑一次实验

| 项目 | 可以验证什么 | 技术 |
| --- | --- | --- |
| [体感鼠标](https://github.com/magixx259/STM32-IMU-AirMouse) | 手柄侧倾后，同样转动 10°，光标还会移动相同距离吗？ | STM32H7 · BMI088 · USB HID · CadQuery |
| [关节电机台架](https://github.com/magixx259/Robotics-Motor-Bench) | 收到错误型号的应答后，状态机会不会继续发运动指令？ | C11 · CAN · 模拟设备 |
| [欠压状态机](https://github.com/magixx259/Embedded-Battery-Guard) | 电压回升会不会清除故障？时钟回绕会不会打断计时？ | C11 · 16 组离线测试 |

### Embedded systems lab

Start with the [mouse motion tests](https://github.com/magixx259/STM32-IMU-AirMouse/blob/main/Firmware/tests/mouse_logic_test.c), the [simulated motor bus](https://github.com/magixx259/Robotics-Motor-Bench/blob/main/tests/bench_test.c) or the [fault-latching tests](https://github.com/magixx259/Embedded-Battery-Guard/blob/main/test_battery_guard.c). All three run on a computer without physical hardware. The image above is a CAD rendering.
