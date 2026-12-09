---
title: EcoNet Linux
description: A project to port mainline Linux to EcoNet MIPS devices
published: true
date: 2026-12-09T09:36:02.583Z
tags: 
editor: markdown
dateCreated: 2025-03-18T22:17:18.480Z
---

# EcoNet Linux
A project to port mainline Linux to EcoNet MIPS SoCs.

![econet_linux_logo.png](/econet_linux_logo.png)

<center>

This project is supported by **[NGI Zero Core](https://nlnet.nl/core/)**, a Horizon Europe funding vehicle administered by **[NLnet](https://nlnet.nl/project/Econet-Linux-mainline/)**.

| [![nlnet.svg](https://nlnet.nl/image/logo_nlnet.svg)](https://nlnet.nl/project/Econet-Linux-mainline/) | [<img src="https://nlnet.nl/image/logos/NGI0Core_tag.svg" width=220/>](https://nlnet.nl/core/) |
|---------:|:--------:|

**Check the [Project Plan](/plan) to see what's coming soon :rocket:**
</center>

## Registrations

Due to a wave of spam, registrations are currently closed. If you would like an account, please contact cjd on the OpenWrt forum.

## EcoNet Linux Support Status
See: [Hardware](/hardware)
* **[EN751221](/hardware/EN751221)** (EN7512, EN7513, EN7521, EN7526)
  * :white_check_mark: Ability to boot to a console
  * :white_check_mark: USB 2.0 support in OpenWRT
  * :white_check_mark: PCIe (Wifi) support in OpenWRT
  * :white_check_mark: Basic Ethernet Support
  * :soon: DSA Ethernet Switch Support
  * :soon: xPON (Fiber) Support (EN7521 & EN7526)
  * :x: xDSL Support (EN7512 & EN7513)
* **[EN751627](/hardware/EN751627)** (EN7516, EN7527)
  * :white_check_mark: Ability to boot to a console
  * :white_check_mark: USB 2.0 support in OpenWRT
  * :white_check_mark: PCIe (Wifi) support in OpenWRT
  * :x: Basic Ethernet Support
  * :x: xPON (Fiber) Support (EN7521 & EN7526)
  * :x: xDSL Support (EN7512 & EN7513)
* **EN7528** (Fiber)
  * :white_check_mark: Ability to boot to a console
* **EN7580** Fiber (10Gb GPON) :x: No support yet
* **[EN7523](/hardware/EN7523)** (EN7523, EN7529, EN7562)
  * Airoha ARM devices which are similar to EcoNet and also documented here
### Current Open Patches and Pull Requests
* **OpenWrt**
  * [DSA Switch Support](https://github.com/openwrt/openwrt/pull/25330)
  * [Pinmux and I2C controller](https://github.com/openwrt/openwrt/pull/26794)
  * [GPON Support](https://github.com/openwrt/openwrt/pull/27122) (:exclamation:)
* **Linux Kernel**
  * [I2C Support](https://lore.kernel.org/linux-i2c/20261119164040.2400580-1-cjd@cjdns.fr/)
  * [Timer support for EN751627/EN7528](https://lore.kernel.org/linux-mips/20261204222334.1085123-1-cjd@cjdns.fr/) v12 RESEND
  * [DSA Switch Support for EN751221](https://lore.kernel.org/netdev/20261029184202.1859843-1-cjd@cjdns.fr/) v4
  * [Exclude 10/100 PHY in MT7530 GPHY (to prevent collision)](https://lore.kernel.org/netdev/20260918161156.377822-1-cjd@cjdns.fr/)
  * [Add EcoNet EN751221 SoC GPHY](https://lore.kernel.org/netdev/20260825193456.1823985-1-cjd@cjdns.fr/) (depends on [net: phy: mediatek: add driver for EcoNet Fast Ethernet SoC PHYs](https://lore.kernel.org/netdev/20260708102341.53919-1-ansuelsmth@gmail.com/), needs update
  * [Add EcoNet EN751221 SoC FEPHY](https://lore.kernel.org/netdev/20260825180421.1804729-1-cjd@cjdns.fr/)
  * [USB PHY](https://lore.kernel.org/linux-mips/20260518141343.401555-1-cjd@cjdns.fr/)
## What are EcoNet SoCs?
EcoNet chips are used in DSL and XPON CPE. They are MIPS, and come from the TrendChip TC3162 heritage. They mostly fall into three categories:
* [EN751221](/hardware/EN751221) based on 34Kc with a custom interrupt controller, and
* [EN751627](/hardware/EN751627) based on MIPS 1004Kc with MIPS_GIC
* EN7528 mostly the same as EN751627 except little endian
* [EN7523](/hardware/EN7523) - Airoha chipset which is ARM based, but otherwise similar to EcoNet chipsets

They have SPI NAND or NOR flash, PCIe, USB, Ethernet, SLIC (VoIP), and XDSL or XPON depending on the chip.

## What is EcoNet?
EcoNet (HK) Limited was a subsidiary of MediaTek who produced broadband devices. In 2021 they were bought by Airoha, another MediaTek subsidiary who makes ARM based broadband chips. EcoNet and Airoha devices have a fair bit in common, but EcoNet devices are MIPS, so the core devices are all quite unique.

## I have an EcoNet device, what can I do with it?
Right now, there is basic support in OpenWRT build that can be run on certain EN751221 and EN7528 devices, including:

* EN751221
  * [Zyxel PMG5617GA](https://openwrt.org/inbox/toh/zyxel/zyxel_pmg5617ga)
  * [TP-Link Archer VR1200v (v2)](https://openwrt.org/inbox/toh/tp-link/archer_vr1200v)
  * [SmartFiber XP8421-B](https://openwrt.org/inbox/toh/evaluation_boards/unbranded_boards/smartfiber_xp8421-b)
  * [Nokia G-240G-E](https://openwrt.org/inbox/toh/bt/g-240g-e_1)
* EN751627
  * **Zyxel EX3301-T0**
  * [Zyxel VMG8825-T50K](https://github.com/koenieee/VMG8825-T50-Openwrt-support/)
  
  
* EN7528
  * **DASAN H660GM-A**

You can:

* Get the source from https://github.com/openwrt/openwrt/
* Get snapshot binaries:
  * **EN751221** --> https://github.com/cjdelisle/OpenWrt-EN751221-Builds/releases/latest
  * **EN7528** --> https://github.com/cjdelisle/OpenWrt-EN7528-Builds/releases/latest

<div style="color:red">

**SUPPORT IS STILL EXPERIMENTAL, YOU MUST HAVE UART PINS CONNECTED**

</div>

If you have an EN751221 or EN7528 which is not on the list, you can still potentially load the generic kernel into memory and jump to it from the bootloader, see the [VR1200v Debricking Guide](https://openwrt.org/inbox/toh/tp-link/archer_vr1200v#debricking) for instructions how to do that.