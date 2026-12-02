# UF4 Digital Power Stack

UF4 开源数字电源项目的仓库入口。STM32G474 四开关同步整流 Buck-Boost 数字电源，输入 7–70 V，输出 1–70 V，双向 0–10 A，开关频率 200 kHz。

本仓库不存放代码，仅通过 git submodule 汇总下列 5 个仓库。

## 仓库一览

| 目录 | 仓库 | 分支 | 内容 |
|------|------|------|------|
| `源码仓库/UF4DigitalPower` | [UF4DigitalPower](https://github.com/tomjim-b/UF4DigitalPower) | main | 下位机固件（STM32G474）：HRTIM + ADC + COMP/EEV + FMAC 100 kHz 电流环 |
| `源码仓库/UF4UpperPower` | [UF4UpperPower](https://github.com/tomjim-b/UF4UpperPower) | UF4DP1_DEBUG | 上位机板固件（STM32H743）：LTDC 480×640 GUI、通信、存储 |
| `源码仓库/UF4COM` | [UF4COM](https://github.com/tomjim-b/UF4COM) | UF4COM_V5 | 通信协议 C11 实现：帧、CRC16、流式解析、命令调度 |
| `源码仓库/UF4DAPLINK` | [UF4DAPLINK](https://github.com/tomjim-b/UF4DAPLINK) | F401 | CMSIS-DAP + 双 CDC 调试器固件 |
| `源码仓库/F4CP` | [F4CP](https://github.com/tomjim-b/F4CP) | F4CP_release | 桌面上位机（Python）：串口、实时曲线、参数、固件升级 |

## 克隆

```bash
git clone --recurse-submodules https://github.com/tomjim-b/UF4-DigitalPower-Stack.git
```

已克隆但未取子模块时补取：

```bash
git submodule update --init --recursive
```

## 更新

```bash
# 拉取各子模块自身的最新提交
git submodule update --remote --merge

# 拉取上游（原始组织）更新：在各子仓库目录内执行
git fetch upstream --depth 1 && git merge upstream/<branch>
```

各子仓库的 `origin` 指向本账号下的 fork，`upstream` 指向 [UF4DigitalPower](https://github.com/UF4DigitalPower) 原始组织。

## 许可

各子仓库许可证以其自身 LICENSE 为准（UF4COM、F4CP、UF4DAPLINK 为 GPL-3.0，UF4UpperPower 为 Other）。
