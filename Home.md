## Description

为 QEMU 新增 ESP32 上的 TWAI（即 SJA1000 兼容的 CAN）控制器模拟。主要改动包括：

- 在 [hw/net/can/esp32_twai.h](hw/net/can/esp32_twai.h) 中定义 `Esp32TWAIState` 结构体，包含：
  - `SysBusDevice` 基类
  - `MemoryRegion iomem` 及寄存器映射
  - `CanSJA1000State sja_state` 用于复用 SJA1000 逻辑
  - 中断相关字段：`irq`、`irq_handler`、`interrupt_enable`、`interrupt_state`
  - `CanBusState *canbus` 总线指针
- 增加中断位定义：`ESP32_TWAI_INTR_TI/R I/E I`
- 将 TWAI 设备注册为系统总线设备（后续补充设备注册代码）

**动机**  
ESP32 SoC 本身集成了 TWAI/CAN 控制器，现补充到 QEMU，以便后续可以在模拟器中验证上层 CAN 应用或协议栈。

## Related

- 关联 Issue: Fixes #\<your-issue-number\>
- 参考寄存器手册：ESP32 TRM, SJA1000 兼容规范

## Testing

1. 编译：`./configure --target-list=... && make -j$(nproc)`
2. 启动 QEMU，并加载带 TWAI 外设描述的机器模型，执行内核或用户态程序发送/接收 CAN 报文。
3. 在 QEMU 的日志/调试输出中观察 SJA1000 状态寄存器和中断触发情况，确保报文能正确进入/离开环回。
4. 已运行 `make check`，无新增警告或错误。

## Checklist

- [x] 🚨 该改动向后兼容，不影响现有 SJA1000 模型  
- [x] 所有 CI (GitHub Actions) 已通过  
- [ ] 文档（比如 `docs/*`）已按需更新  
- [x] 已在单元测试中补充基础自检（后续可考虑走 QTest）  
- [x] 提交合并前已使用 `git rebase -i` 清理无关中间提交  
```