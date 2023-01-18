## AMD Radeon RX 6x50 XT

### 使用 `SSDT-6x50XT-xxxx-GPU-SPOOF.aml` / Use `SSDT-6x50XT-xxxx-GPU-SPOOF.aml`

找到显卡的ACPI路径（设备管理器-显示适配器-显卡右键-属性-详细信息）<br>

Find out dGPU's ACPI path(Device Manager - Display Adapter - Right - Click Graphics Card - Properties - Details)

![image](https://user-images.githubusercontent.com/74492520/212872382-6930a9a8-b462-4f83-8e07-4e309edd3ac9.png)<br>

这张 RX 6650 XT 的ACPI路径就是`_SB_.PCI0.PEG0.PEGP`<br>

This RX 6650 XT's ACPI path is `_SB_.PCI0.PEG0.PEGP`

![6x50](https://user-images.githubusercontent.com/74492520/212874976-f3f4945a-b35b-47d2-b708-75eaa251f9b6.jpg)

将以上三个部分改为 `PCI0.PEG0.PEGP`<br>

Change the above three parts to `PCI0.PEG0.PEGP`

保存为 `ACPI Machine Language Binary` 并且移至ACPI目录下，在OC中加载

Save as `ACPI Machine Language Binary` and move it into ACPI folder. Enable it in OC


## AMD Radeon Framebuffer

**补丁如下 / The patch is as follows**

```
<key>DeviceProperties</key>
    <dict>
        <key>Add</key>
        <dict>
            <key>dGPU PciRoot Deivce</key>
            <dict>
                <key>@0,name</key>
                <string>xxxx</string>
                <key>@1,name</key>
                <string>xxxx</string>
                <key>@2,name</key>
                <string>xxxx</string>
                <key>@3,name</key>
                <string>xxxx</string>
            </dict>
        </dict>
        <key>Delete</key>
        <dict/>
    </dict>
```

将`xxxx`替换为以下内容

Replace `xxxx` with the following

dGPU | Content
-- | --
5500 Series | ATY,Python
5700 Series | ATY,Adder
6600 Series | ATY,Henbury
6800 Series | ATY,Belknap
6900 Series | ATY,Carswell

* **北极星核心不需要此项 / This is not needed for Polaris cards**



