# 上游组件

[English](../upstream-components.md) | 简体中文 | [Русский](../ru-RU/upstream-components.md)

目录可以记录 OpenBlade 所需、由厂商直接托管的组件，同时不会把它当作
Driver Store 驱动包，也不会重新发布其专有文件。这类条目使用独立的
[`OpenBlade.RazerUpstreamComponentCatalogEntry`](../../schemas/upstream-component.schema.json)
架构。

## THX V4 Native 组件

[THX V4 Native 1.1.1.0 条目](../../components/thx-v4-native/1.1.1.0/component.json)
记录了准确的厂商网址、文件大小、SHA-256、Authenticode 签名者，以及当前
Synapse 清单中列出同一文件的已审核 Razer 配置。目录不包含或发布该 DLL。

OpenBlade 可以提供厂商直链下载，但在使用文件前必须同时核对记录的
SHA-256 和 Authenticode 签名。该下载只提供独立 DLL，不会安装 APO 栈或
其他 THX 组件。

这些元数据只作为来源证据，并不证明安装或兼容性。精确设备准入、目标位置
处理、运行时验证和恢复行为由 OpenBlade core 负责。添加此条目的组件检测
工作记录在
[OpenBlade 问题 #808](https://github.com/OpenBladeProject/openblade-core/issues/808)。

## 审核全部受支持型号

[`catalog/applicability.json`](../../catalog/applicability.json) 记录 OpenBlade
全部二十四个型号，以及七个目录条目对每个型号的共 168 条审核结论。`Applicable` 表示来源
支持其适用范围；`NotEstablished` 表示证据不足，并不表示不兼容。这些状态不
授予安装或运行时设备控制权限。

2026-11-12 的审核新增 RZ09-0409 / PID 0276、RZ09-0287 / PID 0234 和 RZ09-0314 / PID 024C。
其专属驱动载体版本分别为 0.1.1.0、0.1.2.0 和 0.1.2.0，另列 BladeNative 1.0.10.1，
没有 THX 资源。[产品 630](../../evidence/source-reviews/rz09-0409.json)和
[产品 564](../../evidence/source-reviews/rz09-0287.json)及
[产品 588](../../evidence/source-reviews/rz09-0314.json)的固定来源保留清单标识。
全部二十一条结论均为 `NotEstablished`；共享组件不证明完整驱动或音频栈适用，
此次审核不增加运行时、驱动安装或物理验证权限。

2026-12-05 的审核新增 RZ09-0406 / PID 0279（产品 633，Blade 17 2021 年中款）。其专属驱动载体版本为
0.1.2.0，另列 BladeNative 1.0.10.1，没有 THX 资源。
[产品 633](../../evidence/source-reviews/rz09-0406.json)的固定来源保留清单标识。
全部七条结论均为 `NotEstablished`。

2026-11-29 的审核新增 RZ09-0369 / PID 026F（产品 623）。其专属驱动载体版本为
0.1.0.0，另列 BladeNative 1.0.10.1，没有 THX 资源。
[产品 623](../../evidence/source-reviews/rz09-0369.json)的固定来源保留清单标识。
全部七条结论均为 `NotEstablished`。

2026-11-07 的审核新增 RZ09-0508、RZ09-0510、RZ09-0509 和 RZ09-0529。三个 2024 型号的清单列出 THX V3 资源；RZ09-0529 列出相同的 V4 Native DLL，但其完整 rznb11 编解码器绑定和安装方案仍未确定。此审核不增加运行时或驱动安装权限。

此次还审核了 RZ09-0370、RZ09-0427、RZ09-0421 和 RZ09-0423。各型号清单
仅列出其 PID 专属的 0.1.2.0 驱动载体和共享的 BladeNative 1.0.10.1 DLL，
未声明 THX 资源。全部七个现有条目对这四个型号均保持 `NotEstablished`。
缺少 THX 声明并不证明不兼容；精确编解码器绑定、调音及完整安装方案仍未审核。
此审核不增加运行时或驱动安装权限。

RZ09-0300、RZ09-0330 和 RZ09-0351 也各自声明专属 PID 驱动载体，版本分别为
0.1.0.0、0.1.2.0 和 0.0.1.0，另有相同的 BladeNative DLL，没有 THX 资源。
其安装程序清单分别指向对应型号的资源清单。这三个型号的全部 21 条结论保持
`NotEstablished`：现有完整驱动栈、THX 音频栈和原生组件、编解码器调音及安装
方案均未确定。

RZ09-0301 / PID 0245 的清单另列专属 0.1.0.0 驱动载体和 BladeNative 1.0.10.1，
未声明 THX 资源。[固定来源](../../evidence/source-reviews/rz09-0301.json)记录了此次审核。
全部七个现有条目对该型号均保持 `NotEstablished`。

2026-10-19 的审核确认 RZ09-0530、RZ09-0528 和 RZ09-0581 的清单包含
THX V4 Native 1.1.1.0；RZ09-0328、RZ09-0482、RZ09-0483 和 RZ09-0484
的已审核清单没有 THX native 资源。现有证据不支持通用 THX 包的说法。
两个驱动栈仍分别限定到各自 PID；相同的 RzCommon 文件和通用子设备匹配项
不代表整个驱动栈通用。

core 新增或更改型号时，必须审核全部驱动栈和组件，更新此记录中固定的 core
版本、型号列表和每条审核结论，再更新组件 `applicableProfiles` 及 core 测试
中的固定副本，并运行两个仓库的测试。新目录条目也必须覆盖所有型号。
core 的型号覆盖检查应在审核与副本更新完成前失败；目录测试会拒绝缺失的
审核结论及适用范围不一致的条目。

## THX 音频驱动组件

[THX 驱动目录](thx-audio-stacks.md)记录准确的 rznb11 和 rznb12 驱动、三个 2023 THX 型号被阻止的旧版 2.6.5 组件候选，以及仅支持 Dolby 的 RZ09-0328。已找到三个旧版型号对应的 THX SCU SpeakerPath 调音数据，以及有签名验证的组件关联规则。仍需查明完整的音效处理链配置、安装顺序，以及重新扫描设备和重启的要求，因此暂不提供全新安装。已恢复的 rznb12 4.2.37.1621 是有条件的全栈全新安装候选；4.2.41.2499 仍缺少匹配的基础安装程序。
