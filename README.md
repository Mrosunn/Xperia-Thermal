# 三代温控优化

**Xperia 1 III · Android 13**　5.10.0　|　MroSung

调整三代 CPU 的温控响应，保留原厂电池与充电管理。

适配机型：XQ-BC72 国行，固件 61.2.G.0.72A。组件：`pdx215-thermal-safe`。

**[下载本地组装包](https://github.com/Mrosunn/Xperia-Thermal/releases/download/v5.10.0/Xperia-Thermal-5.10.0-kit.zip)** · [所需文件及版本校验](https://github.com/Mrosunn/Xperia-Thermal/blob/v5.10.0/tools/REQUIRED.json)

此附件不能直接安装。下载同一发行页的 `assemble.py`，将自己持有的匹配文件放入 `deps` 目录，使用 Python 3 执行：

```text
python assemble.py Xperia-Thermal-5.10.0-kit.zip deps output
```

组装只在电脑上进行，所有依赖及成品都要通过 SHA-256 校验，成功后安装 `output/Xperia-1III-Thermal-5.10.0-Cpu82-88-90-95.zip`。

## 功能

- CPU 分段阈值为 82、88、90、95 ℃，每档低 5 ℃ 后恢复。这里指 CPU 传感器温度。
- 保留原有频率档位、板温、电池和充电规则，没有新增设置入口。

## 使用

1. 仅用于匹配的 XQ-BC72 固件。先停用其他温控替换模块，确保能够恢复原始配置。
2. 通过兼容的模块管理器选择 ZIP，重启后使用。若出现异常发热或充电异常，停用本模块并重启恢复。

完整包包含匹配固件的温控配置，只供个人恢复。
