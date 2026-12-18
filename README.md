# seamless-boot

研究从 U-Boot 到 Linux 内核启动期间可以执行的任务，以及如何把硬件资源平稳移交给应用程序。

第一组实验关注开机动画。目标是让动画伴随内核启动持续播放，系统就绪后立即进入主界面，无需等待动画结束。

**当前进度**　已规划实验和测量方法，尚未适配具体板卡，也没有可直接烧录的固件。

## 实验路线

先按[实验方法](docs/)测量原始启动时间，再完成 01 和 02。根据芯片能力选择 03 至 08 中的路线，各路线可独立验证。

| 编号 | 实验 | 核心问题 |
| --- | --- | --- |
| 01 | [U-Boot 首帧与动画](experiments/01-uboot-animation/) | 首次亮屏是否延迟内核启动？ |
| 02 | [显存与显示接管](experiments/02-framebuffer-handover/) | 切换显示驱动时会黑屏吗？ |
| 03 | [DMA 循环搬运](experiments/03-dma-animation/) | 硬件能定时搬运整帧吗？ |
| 04 | [显示控制器自主换帧](experiments/04-lcdc-animation/) | CPU 停止提交后能自动换帧吗？ |
| 05 | [内核线程播放](experiments/05-kernel-animation/) | 内核最早何时可以更新画面？ |
| 06 | [多核 AMP](experiments/06-amp-animation/) | 辅助核能跨阶段持续运行吗？ |
| 07 | [独立 MCU 协同](experiments/07-mcu-animation/) | 两个处理器如何移交显示资源？ |
| 08 | [TrustZone 可行性评估](experiments/08-trustzone-animation/) | 现有可信固件能否满足调度要求？ |

## 仓库目录

- [docs/](docs/) 放置实验方法、时间点定义和结果模板。
- [platforms/](platforms/) 按厂商和板卡组织硬件配置及补丁。
- [experiments/](experiments/) 按技术路线保存验证步骤、实现和实测结果。
- [common/](common/) 存放跨实验复用的代码。
- [assets/](assets/) 管理测试素材及格式说明。
- [tools/](tools/) 存放资源转换和测量工具。
