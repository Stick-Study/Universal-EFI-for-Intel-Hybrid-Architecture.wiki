6月6日，Apple 正式发布了 macOS 14 Sonoma。macOS 也变得越来越像 iPadOS。在发布后，我吸取了之前的「教训」，并没有第一时间升级，而是选择先观望，事实证明，我做对了！主要原因还是因为博通的免躯卡。那接下来就说说为什么免躯卡挂了，以及目前的解决方案是什么：

## *IO80211*


我们需要先了解一下什么是 IO80211。IO80211 是苹果的一个用于驱动无线网卡的「闭源」的网络框架。IO80211 共有两个版本：***IO80211Family（现在叫IO80211FamilyLegacy）*** 和 ***IO80211FamilyV2（现在叫IO80211Family）***。可以在 *Macintosh HD-System-Library-Extensions*下找到他们。**本文章为避免混淆，统一使用现在名**

### *IO80211FamilyLegacy*

*IO80211FamilyLegacy* 主要是 Apple 为了它的 Airport 而弄出的一个的东西。它所支持的网卡都是「完整」的，连接Wi-Fi，密钥交换等工作都是由系统来完成，

如果你在终端中输入

```
kextstat|grep -i IO80211FamilyLagacy
```

你会看到以下的输出

```
   79    1 0xffffff80020d1000 0x146ffd   0x146ffd   com.apple.iokit.IO80211FamilyLegacy (1200.12.2b1) 4C07538B-62EB-3D6D-AEF9-93BCDCF45FAB <78 53 51 31 27 10 9 8 7 6 3 1>
```

#### 有关信息     

进程名：airportd     

Framework: Apple80211, CoreWifi, CoreWLAN ...     

内置的驱动: AirPortBrcmNIC, AirPortBrcm4360 / 4331 （以及被删了的 AirPortAtheros40 等）    

Low-level drivers: IOPCIFamily

#### 支持的设备

BCM94360CS, BCM94360CD, BCM943602CS, BCM943602CDP 等

### *IO80211Family*

*IO80211Family* 是 Apple 在 macOS Catalina 上发布的第二代 IO80211。IO80211Family 发布的目的是为了增强数据交换和各设备互联。**请注意**，它的工作逻辑和 *IO80211FamilyLegacy* 是完全不同的。它所支持的网卡都是「不完整」的，它们都没有固件，固件都存放在系统中，这也就是为什么不能把白苹果的网卡吹下来装黑苹果上；而且它连接Wi-Fi，密钥交换都是交给网卡来完成的。相当于把 *IO80211FamilyLegacy* 的逻辑直接反了过来。

#### 有关信息   

进程名: airportd 

Framework: Apple80211, CoreWifi, CoreWLAN 

内置的驱动: AppleBCMWLANCore replaces AirPort Brcm series drivers 

Low-level drivers: AppleBCMWLANBusInterfacePCIe Firmware: BCMWLANFirmware4355 / 4364 / 4377 / 43

#### 支持的设备：

BCM4387(M1), BCM4388(M2), BCM4364(iMac19,x / Macmini8,1 / MacbookPro15,x / iMacPro1,1 / MacPro7,1), BCM4355(MacbookAir8,1)

## 网卡挂掉的原因

Apple 删除了 *IO80211FamilyLegacy*，内部的 *AirPortBrcmNIC* 也被删除，那自然也就无法驱动了。

> 那肯定有朋友要说了，如果我把 *IO80211FamilyLegacy* 再用 OpenCore 加载回去不就好了吗？
>
> 答案就是试过了，不可能。
>
> 往 BootKernelExtensions.kc 注入，注不进去；往 SystemKernelExtensions.kc 注入，不说了，看图吧
>
> ![IMG_3044](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/assets/74492520/79d7994f-9acb-4b5b-8319-88a24925e301)
>
> 所有和网络相关的驱动集体挂。

## 解决方法

目前只能希望 Apple 别动 *AppleBroadcomBluetoothUSBTransport*，这样老博通和Intel的蓝牙都还可以使用。然后用博通蓝牙+Intel Wi-Fi，这样 AWDL (AirDrop, Handoff, Universal Clipboard等) 就又可以使用了。

如果 Apple 把蓝牙的USB交换删了，那就玩完了。因为新的一般都是走 UART 或者 PCIe了。

## 第一次希望- June 6, 2023
加载了 ***IO80211FamilyLegacy*** 和 ***IOSkywalkFamily*** 之后，网卡驱动已恢复，网络接口已生成。（所以说，上次只是因为没加载 *IOSkywalkFamily*？？？）

![June_9_1](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/assets/74492520/c2bcc2ac-ee9e-4532-84db-23b8c6d56c27)

![June_9_2](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/assets/74492520/9df604ee-9e69-454d-91bd-f7d50958e8dc)

