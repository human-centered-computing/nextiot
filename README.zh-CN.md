[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextIoT

**状态：仅处于规划及仓库搭建阶段。并不表示已实施、部署、获得研究结果或完成采购。拟由哈兰大学开展首个试点，须获得机构和伦理批准；先使用合成数据，之后邀请农户自愿参加。**

## 目标
为高校、农场及未来的智能环境提供可复用的设备、网关和传感器基础设施。

## 子模块与范围
设备登记；网关接入；时序观测；连接和运行状态；校准、质量及单位；摄像头元数据；经批准的规则和安全执行器指令。

## 讨论与研究问题
- 哪些开放协议和网关设计能降低供应商锁定，并支持农村间歇性网络连接？
- 如何区分真正的变化与漂移、传感器故障、样本缺失、重复或迟到的消息？
- 本地安全联锁、人工授权、审计与离线后备机制如何与自动化并存？

## 边界与职责
负责设备标识和原始遥测。NextIntegration 负责外部系统的适配，NextMonitor 监测服务而非物理量，NextData 编目获授权的数据流，由领域模块解释测量值。NextVision 负责图像推理。禁止 AI 不受限制地操作执行器。

## 拟定的首个里程碑
在隔离的校园和农场租户中接入两台合成设备，模拟温度、土壤湿度、逆变器读数和中断；绘制带单位与质量状态的数据流，经 NextNotify 发送一次模拟告警。首版不下发物理指令。

## 拟定的评估与验收
拒绝所有跨租户访问和无效单位；检测 100% 注入的离线事件；重放 30 分钟断连且不产生重复的持久化事件 ID；记录 p50/p95 延迟、数据完整度和维护负担。以手工记录为基准衡量农户或操作员用时。

## 设计依赖（并非运行时集成）
[NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextFlow](https://github.com/human-centered-computing/nextflow) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextLog](https://github.com/human-centered-computing/nextlog)

**预期使用方:** [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextGeo](https://github.com/human-centered-computing/nextgeo)

## 相关工作与参考资料
- 独立产品仓库: [NextIoT](https://github.com/human-centered-computing/nextiot)
- 规范分析: [NIOT-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextIoT/ANALYSIS.md)
- 研究讨论: [NextAgora / NextIoT](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-iot)
- 框架规范: [NextIoT](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextIoT)

协同提交的文档拉取请求通过审核并合并后，主分支上的规范链接方可使用。

**参考资料（2026-12-06 核查；候选资料，并非获批版本）:**
- [OASIS MQTT 5.0](https://www.oasis-open.org/standard/mqtt-v5-0-os/)
- [Eclipse Mosquitto](https://mosquitto.org/)
- [OGC SensorThings API](https://www.ogc.org/standards/sensorthings/)

实施前须登记负责维护人员和独立审查人员。文档由 AI 协助编写；研究问题与验收目标属于提案，不是研究结论。

HCC 的默认软件许可证为 AGPL-3.0。模型、数据集及导入资源可能适用其他许可证和权限。未复制第三方代码或数据。
