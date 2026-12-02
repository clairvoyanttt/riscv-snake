# RISC-V 贪吃蛇

硬件综合训练三人团队项目，基于自制单周期 RISC-V CPU，在课程版 Logisim 中运行 16×16 贪吃蛇。

## 开始试玩

用课程版 Logisim 20200118 打开 [整机电路 SnakeSystem.circ](snake/system/SnakeSystem.circ)，游戏 ROM 已内嵌。复位并启动时钟后，右键主电路右上方的 `SnakeIO`，选 **查看SnakeIO**。在面板上按白色“开始／暂停”键开局。 [图解和完整步骤](snake/运行与演示.md)

复制工程时保留整个 `snake/`。游戏电路、独立 [诊断电路](snake/system/SnakeSystem-diagnostic.circ)、外设、两个 JAR 和游戏 ROM 都按此目录结构存放。

## 团队分工

先阅读 [三人协作计划书](docs/三人协作计划书.md)，再使用其中对应角色的 Agent 启动指令。

| 角色 | 工作范围 | 实现目录 |
|---|---|---|
| A | CPU 访存、外设译码、整机集成和打包 | snake/system/ |
| B | 按键事件、点阵、食物、分数和状态显示 | snake/io/ |
| C | 游戏汇编、规则测试和 ROM 导出 | snake/game/ |

三人按计划书第 3 节共用接口，独立验证模块后进行联调。A 维护最终电路，B 交付独立外设，C 交付汇编与 ROM。

## 测试和验收

课程版 Logisim 的整机仿真已验证 CPU 读取真实按键、ACK 清除、点阵与 RAM 隔离，也验证了首食、转向、暂停、继续、撞墙和重开。复测命令和诊断读数见 [运行与演示](snake/运行与演示.md)。队友独立试玩和互评视频待团队完成。
