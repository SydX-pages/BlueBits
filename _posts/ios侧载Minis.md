---
title: ios侧载Minis
tags:
  - ios
  - agent
  - apple
  - ai
date: 2026-12-08T09:27:38.369Z
description: 本文介绍如何使用a-Shell mini运行baristore实现ios侧载并侧载Minis
category: Doc
---

# 前置准备

## a-Shell mini + LocalDevVPN

![](./ios侧载Minis/1.png)

直接App Store搜索并安装

## OpenMinis的ipa文件

经过各种搜索最终只找到两个文件，一个1.14版本，一个1.0版本，经过测试1.0可用

[GistWillan](https://gistwillan.top/archive/ipa?q=minis&item=decrypt-download-com.openminis.app)下载站

## 开发者模式

设置 > 隐私与安全 > 开发者模式

打开，重启后按照引导输入密码等

# 运行baristore

## 安装

打开a-Shell mini，运行以下命令

```bash
curl -fsSL https://barismd.github.io/BariStore/install.sh | sh
```

## 运行

第一次安装应该会自动打开，后续直接在a-shell mini中运行`baristore`即可运行，界面如下

![](./ios侧载Minis/2.png)

# 侧载

## 安装IPA

选择baristore右上角的Add IPA，在本地文件中找到OpenMinis的ipa文件

![](./ios侧载Minis/3.png)

之后建议勾选Remove Extensions，然后安装即可。

## 信任设备

设置 > 通用 > VPN与设备管理

信任开发者（应该是你自己的账号）
