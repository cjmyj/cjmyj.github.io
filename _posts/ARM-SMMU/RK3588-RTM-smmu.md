---
layout: post
title: "RK3588对SMMU支持介绍"
date: 2026-11-12 10:00:00 +0800
categories: [ARM-SMMU]
tags: [Linux, ARM64, SMMU, IOMMU]
---

# Block Diagram 框图
mmu600_pcie 连接了5个pcie控制器，mmu600_php 连接了USB3/GMAC/SATA控制器；
Bridge_PCIe/Bridge_PHP 将按照先进先出的方式对来自不同主设备的请求进行仲裁。
![alt text](image.png)


# 功能描述
> 参考下面的文档有详细记载
> Arm® CoreLink™ MMU-600 System Memory Management Unit Technical Reference Manual 