---
title: "常见的USB协议"
collection: teaching
type: "技术"
excerpt: ''
permalink: /teaching/usb_protocol
date: 2026-12-14 15:37:00
---

# 简介

    最近在项目中要使用这个玩意， 按照以往的经验， USB协议应该也是要分层的， 我吭哧吭哧的去研究传输层协议， 以为应用层协议可以自定义，结果和同事一对接，发下他们对传输层协议没有感念，只有应用层的协议。
  两边开会对不齐， 我当时都笑了，哈哈， 原来现在都是复用现有的公开应用层协议格式，只要定义传输的业务字段就可以了。 我太落后了， 哈哈，哈哈哈。

# USB协议分层

  哈哈哈， 还是有这个东西， 哈哈哈， 沉淀出来的东西， 还是得分层。

## 5个核心层级

### 1. 物理层与电气接口层（PHY / Electrical & Connector Layer）

  负责差分信号收发、位编码/解码、插拔检测与供电（VBUS、D+/D- 或高速 TX/RX 差分对，以及 Type-C CC 角色与 USB PD 供电协商）。

### 2. 总线与传输层（Bus / Transaction & Transfer Layer）

  由硬件控制器（SIE / xHCI / DCD）与传输管道构成，把业务数据拆分为数据包（Token / Data / Handshake 或高速包），
  并通过 Control、Interrupt、Bulk、Isochronous 四种传输类型完成调度与重传控制。  

### 3. USB 核心与设备枚举层（USB Core & Enumeration Layer）
  
    管理设备地址分配、总线复位、描述符读取（Device / Configuration / Interface / Endpoint / IAD）、配置选择与带宽/电源管理，建立逻辑端点与管道映射。

### 4. USB Class / 功能驱动层（Class / Function Driver Layer）

   按类规范解析或封装业务语义（如 CDC ACM、HID、MSC、UVC、UAC 或 Vendor Class），向上暴露标准操作系统接口或协议回调。

### 5. 应用与系统服务层（Application & OS Subsystem Layer）

  面向最终业务与用户态/应用逻辑（串口/TTY、文件系统、相机/音视频框架、自定义上位机或 MCU 业务任务）。

## 使用情况

  我们一般使用4，5层， 也是自定义这块，HIP是最常见的，CDC ACM 我们也要用到， 哈哈，哈哈哈


