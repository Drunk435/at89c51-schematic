# AT89C51 单片机最小系统原理图与 PCB

## 项目简介

基于 AT89C51 单片机，使用 Altium Designer 6 绘制的完整最小系统原理图和 PCB 设计，包含芯片正常运行所需的全部外围电路，并生成了光绘文件（Gerber）。

## 文件说明

### 原理图 (.SchDoc)
| 文件 | 说明 |
|------|------|
| `20245532235-80C51.SchDoc` | AT89C51 主控 + 晶振 + 复位电路 |
| `20245532235-Power.SchDoc` | 5V 电源输入 + 去耦电容 |
| `20245532235-IO.SchDoc` | P0-P3 I/O 口排针引出 |
| `20245532235-Ext.SchDoc` | 外部扩展接口 |
| `20245532235-Serial.SchDoc` | 串口通信（P3.0/P3.1） |
| `20245532235  母图.SchDoc` | 顶层母图 |
| `Sheet1.SchDoc` | 标题页 |

### 工程与库
| 文件 | 说明 |
|------|------|
| `20245532235-ZSQPROJECT1.PRJPCB` | AD6 工程文件 |
| `35 Schlib1.SchLib` | 原理图元件库 |
| `35 zsqPcbLib1.PcbLib` | PCB 封装库 |

### PCB
| 文件 | 说明 |
|------|------|
| `PCB1.PcbDoc` | PCB 布局设计 |

### 光绘文件 (Gerber)
| 文件 | 说明 |
|------|------|
| `CAMtastic1.Cam` | 顶层/底层线路 |
| `CAMtastic5.Cam` | 阻焊层 |
| `CAMtastic6.Cam` | 丝印层 |

## 关键电路设计

- **时钟电路**：12MHz 晶振 + 两个 30pF 负载电容
- **复位电路**：10KΩ 上拉电阻 + 10μF 电解电容 + 轻触按键（高电平复位）
- **EA/VPP**：接 VCC，从内部 Flash 执行程序
- **去耦电容**：每对 VCC/GND 之间 100nF
- **I/O 引出**：P0-P3 四组 8 位 I/O 通过排针引出

## 工具

Altium Designer 6
