# CanopenPlus

## 项目简介 | Project Introduction

**CanopenPlus** 是一套**可配置的、双协议兼容**的开源 CANopen / CANopen FD 协议栈。

与现有方案不同，本项目旨在打造一套统一的通信引擎——**通过简单的编译配置（宏定义或构建选项）**，即可在**经典 CANopen (CiA 301)** 与 **CANopen FD (CiA 1301)** 之间灵活切换。无论是传统的 8 字节 PDO/SDO，还是新一代的 64 字节 PDO/USDO，都能在同一套代码框架下完美支持。

---

## 背景与动机 | Background & Motivation

我接触 CANopen 协议栈已有十几年，直到最近两年才开始深入研究。虽然对协议本身已相当熟悉，但距离“精通”仍有很长的路。

目前我主要使用 STM32 系列 MCU，这些芯片大多内置了 CAN FD 控制器，并且 ST 的 HAL 库对 CAN FD 提供了良好的封装。然而，令人遗憾的是，**至今还没有一个成熟的、开源的 CANopen FD 协议栈**。市场上虽然有商业的CanopenFD协议栈，但价格昂贵。

CANopen FD 标准（如 CiA 1301）发布已久，但由于 CiA 组织对标准文档的封闭政策，普通开发者很难获得官方规范，这可能是导致开源实现缺失的重要原因。但在我看来，互联网上已有的公开信息（技术博客、演讲视频、厂商应用笔记等）已经足够我们搭建一套可用的 CANopen FD 协议栈;因此，我决定开始这个尝试。

在日常使用 CANopen 时，我深受 **SDO 4 字节限制** 和 **PDO 8 字节限制** 的困扰。对我来说，许多高级功能并非必需，因此在我的实现中，核心目标是：
- **USDO（Universal Service Data Object）**
- **64 字节 PDO**

---

## 核心特性 | Core Features

- **双协议兼容**：一套代码，通过宏定义（`CANOPEN_FD_ENABLE`）在 Classic CANopen 与 CANopen FD 间平滑切换。
- **高度可配置**：无论是对象字典大小、PDO 数量，还是 USDO/SDO 通道，均可按需裁剪，适应从低端 MCU 到高性能处理器的各种场景。
- **C++ 全栈开发**：协议栈及配套工具均采用现代 C++ 编写，兼顾嵌入式环境的高效性与代码的可维护性。
- **免费开源**：基于 Apache License 2.0，允许商业闭源集成，为医疗、工业等高认证要求行业提供代码透明度。

---

## 开发计划 | Development Plan

- **第 1 年（业余时间）**：完成 **从站（Slave）** 核心框架，实现 Classic CANopen 全特性 + CANopen FD 的 USDO 与 64 字节 PDO。
- **第 2 年（业余时间）**：完成 **主站（Master）** 以及配套的 EDS 管理工具、图形化配置工具（`CanopenPlus Configurator`）。

**特别说明**：配置工具将采用免费试用 + 企业授权模式，协议栈本身则永久开源免费。

我不确定能否如期完成，但这件事我已渴望多年，现在终于迈出了第一步。

---

## 开源与社区 | Open Source & Community

我会持续在 GitHub 上分享：
- 我收集到的相关技术资料
- 完整的代码实现过程
- 开发中的思考和经验

希望能推动一个兼容 CANopen FD 的开源生态健康发展，也欢迎志同道合的开发者一起参与、讨论和贡献。

---

## 许可证 | License

本项目采用 **Apache License 2.0**，具体内容请参见 [LICENSE](LICENSE) 文件。

---

## 联系方式 | Contact

- GitHub Issues / Discussions
- carolbox@gmail.com   1889518@qq.com

---

**“千里之行，始于足下。”**  


---

# CanopenPlus (English Version)

## Project Introduction

**CanopenPlus** is a **configurable, dual-protocol compatible** open-source CANopen / CANopen FD stack.

Unlike existing opensource solutions, this project aims to build a unified communication engine. **With simple compile-time configurations (macro definitions or build options)**, you can seamlessly switch between **Classic CANopen (CiA 301)** and **CANopen FD (CiA 1301)**. Whether it is the traditional 8-byte PDO/SDO or the next-generation 64-byte PDO/USDO, everything is supported under a single codebase.

---

## Background & Motivation

I have been working with CANopen protocol stacks for over a decade, but only in the last two years have I started to study them in depth. While I am fairly familiar with the protocol, there is still a long way to go before mastery.

Currently, I mainly use STM32 MCUs, most of which come with built‑in CAN FD controllers, and ST’s HAL library provides good support for CAN FD. However, it is regrettable that **there is still no mature, open-source CANopen FD protocol stack** available.

The CANopen FD standards (e.g., CiA 1301) have been published for many years, but due to the CiA organization’s restrictive policy on document access, ordinary developers cannot easily obtain the official specifications. This may be the main reason why no open-source implementation has emerged. In my opinion, the publicly available information on the internet (technical blogs, presentation videos, vendor application notes, etc.) is already sufficient to build a working CANopen FD stack. Therefore, I have decided to take on this challenge.

In my daily use of CANopen, I have often been limited by **the 4‑byte restriction of SDO** and **the 8‑byte restriction of PDO**. For me, many advanced features are not essential, so my implementation will focus on:
- **USDO (Universal Service Data Object)**
- **64‑byte PDO**

---

## Core Features

- **Dual-Protocol Compatibility**: A single codebase that switches between Classic CANopen and CANopen FD via a macro definition (e.g., `CANOPEN_FD_ENABLE`).
- **Highly Configurable**: From object dictionary size and PDO count to USDO/SDO channels, everything is scalable to fit MCUs ranging from low-end to high-performance processors.
- **Modern C++ Stack**: Both the protocol stack and its tools are developed in modern C++, balancing embedded efficiency with code maintainability.
- **Free & Open Source**: Licensed under Apache License 2.0, allowing commercial closed-source integration while providing code transparency for regulated industries (medical, industrial, etc.).

---

## Development Plan

- **Year 1 (in my spare time)**: Implement the **Slave** core framework, covering full Classic CANopen features plus CANopen FD USDO and 64‑byte PDO.
- **Year 2 (in my spare time)**: Implement the **Master** stack, along with EDS management and a graphical configuration tool (`CanopenPlus Configurator`).

**Note**: The configuration tool will adopt a "free trial + enterprise license" model, while the protocol stack itself remains permanently open-source and free.

I am not sure whether I can complete this on schedule, but I have been wanting to do this for a long time – and now I have finally taken the first step.

---

## Open Source & Community

I will continuously share on GitHub:
- Technical materials I have collected
- The complete code development process
- My thoughts and lessons learned during development

I hope to foster a healthy, open‑source ecosystem that is compatible with CANopen FD. Developers who share the same vision are welcome to join, discuss, and contribute.

---

## License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.

---

## Contact

- GitHub Issues / Discussions
- Or via email carolbox@gmail.com

---

**“A journey of a thousand miles begins with a single step.”**  
