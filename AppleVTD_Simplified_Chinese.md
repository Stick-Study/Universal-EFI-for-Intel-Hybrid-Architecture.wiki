正在重写中......

## 概述

从 macOS Monterey 开始，Apple 的原生硬件需要 VT-d 来提供 DMA 重映射策略。 旨在启用网络适配器和雷电控制器。
> 例如：*Aquantia 10GbE* 和 *Intel 2.5GbE* 需要 AppleVTD 已启用他们。

## 注意⚠️
* 从Intel 600系列主板上，DMAR 表中没有 *Reserved Memory Region*，只有 *IOAPIC*。所以，您「无需」在12代及更新主板上修复 DMAR。
* 黑苹果对于 AppleVTD 的兼容性非常差，所以您可能启用 AppleVTD 后出现各种奇怪的问题。比如：无线网卡无法使用

## 需求

| 设备 |                                                              |
| ---- | ------------------------------------------------------------ |
| 主板 | 支持 VT-d 的主板                                             |
| CPU  | 兼容 Intel VT-d 的 CPU。 通常情况下，从 2012 年及更新主板都支持此项。 |

启用 AppleVTD 需要以下项目（每一项都是必需的）：
1. Kernel --> Quirks --> DisableIoMapper --> Disabled（仅影响 macOS）
2. ACPI --> Add --> [SSDT-DMAR.aml](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/wiki/AppleVTD_Simplified_Chinese#%E4%BF%AE%E5%A4%8D-dmar-%E8%A1%A8) --> Enabled **(如果需要)**（影响所有操作系统）
3. ACPI --> Delete --> [Drop DMAR](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/wiki/AppleVTD_Simplified_Chinese#%E4%BF%AE%E5%A4%8D-dmar-%E8%A1%A8) --> Enabled **(如果需要)**（影响所有操作系统）
4. BIOS 设置 --> VT-d --> Enable

**以下是详细操作**

## 启用 AppleVTD

### 第 1 步：在 BIOS/UEFI 中启用 VT-d
1. 在您的机器上，将系统引导至 BIOS
2. 在 BIOS 下，找到 Intel VT-d。 在某些机器上，名称可以简单地为 VT-d。 在一些服务器主板上，该选项隐藏在北桥或芯片组选项卡下
3. 将 VT-d 设置为启用
4. 重新启动系统并启动到 macOS

### 第 2 步：配置 Quirks

1. 挂载你的ESP
2. 从 EFI/OC 目录打开您的 *config.plist*
3. 在 Kernel 部分禁用 ***DisableIoMapper*** 
![DisableIoMapper](https://user-images.githubusercontent.com/74492520/219931914-fcb60875-9dcf-44d5-84bb-f164dc4c14a9.png)
4. 从 config.plist 的 NVRAM 部分的 7C436110-AB2A-4BBB-A880-FE41995C9F82 UUID 列表下的 boot-args 中删除 `dart=0`
5. 保存你的 *config.plist*

### 第 3 步：重新启动系统
执行上述所有步骤后，重新启动系统以使应用的更改生效。 建议至少两次。 你现在应该启用了 VT-d

**注**：
如果您没有看到 AppleVTD 或有网络问题，您需要[修复您的 DMAR 表](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/wiki/AppleVTD_Simplified_Chinese#%E4%BF%AE%E5%A4%8D-dmar-%E8%A1%A8)

> 从Intel 600系列主板上，DMAR 表中没有 *Reserved Memory Region*，只有 *IOAPIC*

## 修复 DMAR 表

在一些系统上（通常是内存小于 64GB 的台式机和内存小于 16GB 的笔记本电脑），启用 VT-d 时是少数特定设备（例如 Antelope 音频接口和其他支持 Thunderbolt 的设备）的某些主要功能所必需的， 包括一些以太网卡，系统开始表现奇怪，可能会突然出现一个问题，并导致网络设备不再工作，包括以太网和 WiFi。 在 系统偏好设置>网络 中检查设备时，网络适配器处于循环状态（链接后迅速断开）但永远不会连接。 此外，如果您在 BIOS 中启用其他设备（例如 IGPU），WiFi 可能会中断。

来自 OpenCore 文档（DisableIoMapper 部分）

“固件中错误配置的 IOMMU 可能会导致以太网或 Wi-Fi 适配器等设备损坏。例如，以太网适配器可能会无限循环地连接网络，而 Wi-Fi 适配器可能无法发现网络。技嘉 是遇到这些问题的最常见的制造商之一。”

在运行 Big Sur 及更高版本的系统上会出现此类问题。 为了克服这个问题，用户@yosoyoco 想出了一个修复方法，想法是通过从本机 OEM DMAR 表中删除 *Reserved Memory Region* 来修复 DMAR 表，然后进一步删除 OEM DMAR 表，并使用修改后的 DMAR 表。 尽管运行 Big Sur 及更高版本的系统（主要是消费级台式机和少数笔记本电脑）需要此修复程序，但一些用户也已在 Catalina 和之前报告过此类问题。

### 第 1 步：提取本机 ACPI 表

第一步是提取本机 ACPI 表。 您可以直接使用 MaciASL 提取 DMAR 表。 按照以下步骤使用 MaciASL 提取 DMAR 表。

1. 下载 [MaciASL](https://github.com/acidanthera/MaciASL)
2. 移动 MaciASL 到应用程序文件夹
3. 打开 MaciASL
4. 使用 文件>从 ACPI 获取 选项打开 DMAR 表
![ACPI_DMAR](https://user-images.githubusercontent.com/74492520/220623582-eedef6a3-3945-4fbe-9ec0-3d646ba5a8b5.png)
5. 转到文件，然后选择另存为选项
6. 将出现一个对话框，询问保存文件的位置和文件格式。 选择您选择的位置，然后在文件格式选项中选择 ACPI Machine Language Binary
7. 单击保存

### 第 2 步：删除 Reserved Memory Regions

获得 DMAR 表后，下一步是删除保留内存区域。 要删除保留的内存区域，请按照以下步骤操作。

1. 使用 MaciASL 打开 DMAR.aml 文件
2. 找到 Memory Regions 并删除它们。
![Remove_Reserved_Memory_Regions](https://user-images.githubusercontent.com/74492520/220623679-36149499-44fa-4431-9231-a4efbe9845b7.png)
3. 单击编译按钮并在编译器摘要中查找错误。 如果有错误，修复它并再次点击编译。
4. 使用 文件>保存 选项将更改保存到 SSDT。

### 第 3 步：安装 SSDT

下一步是安装固定的 DMAR SSDT。 按照以下步骤安装 SSDT。

1. 挂载您的ESP
2. 将 SSDT-DMAR.aml 复制到 EFI/OC/ACPI 目录。 您还需要在 config.plist 的 ACPI>Add 中添加相同的 ACPI 条目
![SSDT-DMAR](https://user-images.githubusercontent.com/74492520/220623754-5778fe21-22b2-4d2a-862d-db37980107ca.png)
3. 保存您的 config.plist

### 第 4 步：删除原来的 DMAR 表

下一步是删除本机 DMAR 表以防止加载，而是使用修复后 DMAR 表的版本。 按照以下步骤删除原来的 DMAR 表。

1. 使用任意编辑器打开 EFI/OC 目录下的 config.plist。
2. 将 DMAR 添加到 config.plist 的 ACPI>Delete 部分下的 TableSignature 中，并启用该条目。
![Drop_DMAR](https://user-images.githubusercontent.com/74492520/220623816-f063cd72-0090-4a8e-82ce-707d34a86c74.png)
3. 保存你的config.plist

### 第 5 步：重新启动系统

执行上述所有步骤后，重新启动系统以使应用的更改生效。 建议至少重置 NVRAM 两次。 网络适配器现在应该稳定使用了。

## 验证 AppleVTD

重新启动后，最后一步是检查和验证 AppleVTD 功能，是否在 macOS 下加载。 按照以下步骤验证 AppleVTD。

### 第 1 步：下载并打开 [IOReg](https://github.com/utopia-team/IORegistryExplorer)。

验证 AppleVTD 属性。 AppleVTD 属性位于 *AppleACPIPlatformExpert* 节点下。
![IOReg_AppleVTD](https://user-images.githubusercontent.com/74492520/219931829-cb2a3b1c-68c9-4d0e-810f-a13ff3e85f41.png)
**注**：
如果还是无法启用，您需要添加 [***SSDT-DMAC***](https://github.com/Fu-Yuxuan-hub/General-EFI-for-H610-B660-Z690-B760-Z790/wiki/AppleVTD_Simplified_Chinese#dmacdirect-memory-access-controller)

## DMAC（Direct Memory Access Controller）

如果 AppleVTD 仍然无法工作，通过 *SSDT-DMAC* 添加 DMAC 设备可能会解决此问题，macOS 可以通过它以访问所有内存区域，这可以使 AppleVTD 工作。 然而，AppleVTD 在大多数情况下无需注入 DMAC 即可正常工作，因此它并不常见。

   <details>
   <summary>DMAC 适用于以下SMBIOS:</summary>
   <pre><code>iMac: 5,1 to 20,x
   iMacPro1,1
   MacBook: 1,1 to 9,1
   MacBookAir: 1,1 to 9,1
   MacBookPro: 1,1 to 16,1
   MacMini: 1,1 to 8,1
   MacPro: 1,1 to 7,1
   Xserve: 1,3 to 3,1;
   </code></pre>
   </details>

### 第 1 步：添加 SSDT-DMAC

   **SSDT-DMAC**：
   ```
   //Add DMAC
   DefinitionBlock ("", "SSDT", 2, "OCLT", "DMAC", 0)
   {
       External(_SB.PCI0.LPCB, DeviceObj)
       Scope (_SB.PCI0.LPCB)
       {
           Device (DMAC)
           {
               Name (_HID, EisaId ("PNP0200"))
               Name (_CRS, ResourceTemplate ()
               {
                   IO (Decode16,
                       0x0000,             // Range Minimum
                       0x0000,             // Range Maximum
                       0x01,               // Alignment
                       0x20,               // Length
                       )
                   IO (Decode16,
                       0x0081,             // Range Minimum
                       0x0081,             // Range Maximum
                       0x01,               // Alignment
                       0x11,               // Length
                       )
                   IO (Decode16,
                       0x0093,             // Range Minimum
                       0x0093,             // Range Maximum
                       0x01,               // Alignment
                       0x0D,               // Length
                       )
                   IO (Decode16,
                       0x00C0,             // Range Minimum
                       0x00C0,             // Range Maximum
                       0x01,               // Alignment
                       0x20,               // Length
                       )
                   DMA (Compatibility, NotBusMaster, Transfer8_16, )
                       {4}
               })
               Method (_STA, 0, NotSerialized)
               {
                   If (_OSI ("Darwin"))
                   {
                       Return (0x0F)
                   }
                   Else
                   {
                       Return (Zero)
                   }
               }
           }
       }
   }
   ```
**注**：<br>
在 DSDT 中，搜索：`PNP0200` 或 `DMAC`<br>
如果缺少，请添加此项（导出为 .aml）<br>
⚠️ 使用此补丁时，请确保SSDT中使用的 LPC Bus（LPC 或 LPCB）的ACPI路径与系统 DSDT 中使用的一致。

### 验证补丁是否有效
1. 将 SSDT-DMAC.aml 添加到您的 EFI 的 ACPI 文件夹和 config.plist 中
2. 重新启动系统
3. 打开 IOReg 并搜索 DMAC
4. 如果添加成功，如下图所示。 数组 IODeviceMemory 应包含更多条目和数据：
![IOReg_DMAC](https://user-images.githubusercontent.com/74492520/219932813-1614e450-eb97-4b25-a28a-6f12ef33e1fe.png)