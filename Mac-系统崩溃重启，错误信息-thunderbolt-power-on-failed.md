* https://apple.stackexchange.com/questions/338741/mac-keeps-restarting-with-kernel-panic-upsb-thunderbolt-power-on-failed
* https://www.reddit.com/r/MacOS/comments/eidbdz/16_mbp_catalina_crash_every_day_when_going_or/

Mac keeps restarting with kernel panic “UPSB thunderbolt power on failed”

[![2LLy9K.png](https://z3.ax1x.com/2021/06/16/2LLy9K.png)](https://imgtu.com/i/2LLy9K)

```
panic(cpu 0 caller 0xffffff800d98d8aa): "DSB0(MacBookPro16,1): thunderbolt power on failed 0xffffffff\n"@/System/Volumes/Data/SWE/macOS/BuildRoots/e90674e518/Library/Caches/com.apple.xbs/Sources/IOPCIFamily/IOPCIFamily-428.120.4/IOPCIBridge.cpp:1433
Backtrace (CPU 0), Frame : Return Address
0xffffffa0bc5fb960 : 0xffffff800ae8e0dd 
0xffffffa0bc5fb9b0 : 0xffffff800afd4f33 
0xffffffa0bc5fb9f0 : 0xffffff800afc552a 
0xffffffa0bc5fba40 : 0xffffff800ae32a2f 
0xffffffa0bc5fba60 : 0xffffff800ae8d8fd 
0xffffffa0bc5fbb80 : 0xffffff800ae8dbf3 
0xffffffa0bc5fbbf0 : 0xffffff800b69d81a 
0xffffffa0bc5fbc60 : 0xffffff800d98d8aa 
0xffffffa0bc5fbc80 : 0xffffff800d973521 
0xffffffa0bc5fbce0 : 0xffffff800d9736d4 
0xffffffa0bc5fbd20 : 0xffffff800d97387a 
0xffffffa0bc5fbd60 : 0xffffff800d973a53 
0xffffffa0bc5fbd80 : 0xffffff800d971be2 
0xffffffa0bc5fbdd0 : 0xffffff800d97c9f3 
0xffffffa0bc5fbdf0 : 0xffffff800b5d3811 
0xffffffa0bc5fbe60 : 0xffffff800b5d35aa 
0xffffffa0bc5fbe80 : 0xffffff800aed46c5 
0xffffffa0bc5fbef0 : 0xffffff800aed5634 
0xffffffa0bc5fbfa0 : 0xffffff800ae3213e 
      Kernel Extensions in backtrace:
         com.apple.iokit.IOPCIFamily(2.9)[99A70889-A31C-3B25-8E88-ADD3F317E4E4]@0xffffff800d96a000->0xffffff800d992fff

Process name corresponding to current thread: kernel_task
Boot args: chunklist-security-epoch=0 -chunklist-no-rev2-dev

Mac OS version:
20F71

Kernel version:
Darwin Kernel Version 20.5.0: Sat May  8 05:10:33 PDT 2021; root:xnu-7195.121.3~9/RELEASE_X86_64
Kernel UUID: 52A1E876-863E-38E3-AC80-09BBAB13B752
KernelCache slide: 0x000000000ac00000
KernelCache base:  0xffffff800ae00000
Kernel slide:      0x000000000ac10000
Kernel text base:  0xffffff800ae10000
__HIB  text base: 0xffffff800ad00000
System model name: MacBookPro16,1 (Mac-E1008331FDC96864)
System shutdown begun: NO
Hibernation exit count: 0

System uptime in nanoseconds: 4677428282439
Last Sleep:           absolute           base_tsc          base_nano
  Uptime  : 0x000004410c738bd0
  Sleep   : 0x0000000000000000 0x0000000000000000 0x0000000000000000
  Wake    : 0x0000000000000000 0x0000001b210bc39e 0x0000000000000000
last started kext at 1064965715079: >usb.!UHub	1.2 (addr 0xffffff800dd88000, size 163840)
last stopped kext at 853087391425: |IOHDA!F	283.15 (addr 0xffffff7fa4799000, size 16384)
loaded kexts:
>AGPM	122.1
>!APlatformEnabler	2.7.0d0
>X86PlatformShim	1.0.0
@filesystems.autofs	3.0
@fileutil	20.036.15
>!ATopCaseHIDEventDriver	4050.1
>!AHIDALSService	1
@kext.AMDRadeonX6000	4.0.5
>!AUpstreamUserClient	3.6.8
>AGDCBacklightControl	6.3.3
@kext.AMDRadeonServiceManager	4.0.5
>!AMCCSControl	1.14
>!A!IPCHPMC	2.0.1
>!ABridgeAudio!C	140.4
>!A!IKBLGraphics	16.0.4
>!AThunderboltIP	4.0.3
>BridgeAudioCommunication	140.4
>!AGraphicsDevicePolicy	6.3.3
>!A!ICFLGraphicsFramebuffer	16.0.4
@AGDCPluginDisplayMetrics	6.3.3
>!AGFXHDA	100.1.433
>pmtelemetry	1
|IOUserEthernet	1.0.1
>usb.!UUserHCI	1
|IO!BSerialManager	8.0.5d7
@Dont_Steal_Mac_OS_X	7.0.0
>!AHV	1
>!ADiskImages2	1
>!A!ISlowAdaptiveClocking	4.0.0
>!AMuxControl2	6.3.3
>!AAVEBridge	6.1
>BCMWLANFirmware4378.Hashstore	1
>BCMWLANFirmware4377.Hashstore	1
>BCMWLANFirmware4364.Hashstore	1
>BCMWLANFirmware4355.Hashstore	1
>!AFileSystemDriver	3.0.1
@filesystems.tmpfs	1
@filesystems.hfs.kext	556.100.11
@BootCache	40
@!AFSCompression.!AFSCompressionTypeZlib	1.0.0
@!AFSCompression.!AFSCompressionTypeDataless	1.0.0d1
>!ABCMWLANBusInterfacePCIeMac	1
@filesystems.apfs	1677.120.9
@private.KextAudit	1.0
>!ASmartBatteryManager	161.0.0
>!AACPIButtons	6.1
>!ASMBIOS	2.1
>!AACPIEC	6.1
>!AAPIC	1.7
@!ASystemPolicy	2.0.0
@nke.applicationfirewall	311
|IOKitRegistryCompatibility	1
|EndpointSecurity	1
>usb.!UHub	1.2
@kext.triggers	1.0
>!AHIDKeyboard	224
>!AActuatorDriver	4440.3
>!AMultitouchDriver	4440.3
>!AInputDeviceSupport	4400.35
>!AHS!BDriver	4050.1
>IO!BHIDDriver	8.0.5d7
@kext.AMDRadeonX6100HWLibs	1.0
@kext.AMDRadeonX6000HWServices	4.0.5
>!ABacklightExpert	1.1.0
>!ASMBus!C	1.0.18d1
>!AThunderboltDPOutAdapter	8.1.4
>X86PlatformPlugin	1.0.0
>IOPlatformPlugin!F	6.0.0d8
@kext.AMDRadeonX6000Framebuffer	4.0.5
|IO!BHost!CUARTTransport	8.0.5d7
|IO!BHost!CTransport	8.0.5d7
@kext.AMDSupport	4.0.5
>!A!ILpssUARTv1	3.0.60
>!A!ILpssUARTCommon	3.0.60
>!AOnboardSerial	1.0
|IOAccelerator!F2	442.9
|IONDRVSupport	585.1
|IOAudio!F	300.6.1
@vecLib.kext	1.2.0
|IOAVB!F	940.4
@plugin.IOgPTPPlugin	985.2
|IOEthernetAVB!C	1.1.0
@!AGPUWrangler	6.3.3
|IOSlowAdaptiveClocking!F	1.0.0
>!AGraphicsControl	6.3.3
@!AGraphicsDeviceControl	6.3.3
|IOGraphics!F	585.1
>usb.IOUSBHostHIDDevice	1.2
>usb.cdc.ncm	5.0.0
>usb.cdc.ecm	5.0.0
>usb.cdc	5.0.0
>usb.networking	5.0.0
>usb.!UHostCompositeDevice	1.2
>!AThunderboltPCIDownAdapter	4.1.1
>!AThunderboltDPInAdapter	8.1.4
>!AThunderboltDPAdapter!F	8.1.4
>!AHPM	3.4.4
>!A!ILpssI2C!C	3.0.60
>!A!ILpssI2C	3.0.60
>!A!ILpssDmac	3.0.60
>!ABSDKextStarter	3
|IOSurface	290.8.1
@filesystems.hfs.encodings.kext	1
>!ABCMWLANCoreMac	1.0.0
|IOSerial!F	11
|IO80211!FV2	1200.12.2b1
|IOSkywalk!F	1
>mDNSOffloadUserClient	1.0.1b8
>IOImageLoader	1.0.0
>corecapture	1.0.4
>!AXsanScheme	3
>usb.!UVHCIBCE	1.2
>usb.!UVHCICommonBCE	1.0
>usb.!UVHCI	1.2
>usb.!UVHCICommon	1.0
>!AEffaceableNOR	1.0
|IOBufferCopy!C	1.1.0
|IOBufferCopyEngine!F	1
|IONVMe!F	2.1.0
>!AThunderboltNHI	7.2.8
|IOThunderbolt!F	9.3.2
>usb.!UXHCIPCI	1.2
>usb.!UXHCI	1.2
>usb.!UHostPacketFilter	1.0
|IOUSB!F	900.4.2
>!AEFINVRAM	2.1
>!AEFIRuntime	2.1
>!ASMCRTC	1.0
|IOSMBus!F	1.1
|IOHID!F	2.0.0
$!AImage4	3.0.0
|IOTimeSync!F	985.2
|IONetworking!F	3.4
>DiskImages	493.0.0
|IO!B!F	8.0.5d7
|IOReport!F	47
|IO!BPacketLogger	8.0.5d7
$quarantine	4
$sandbox	300.0
@kext.!AMatch	1.0.0d1
|CoreAnalytics!F	1
>!ASSE	1.0
>!AKeyStore	2
>!UTDM	511.120.2
|IOUSBMass!SDriver	184.121.1
|IOSCSIBlockCommandsDevice	436.121.1
|IO!S!F	2.1
|IOSCSIArchitectureModel!F	436.121.1
>!AMobileFileIntegrity	1.0.5
@kext.CoreTrust	1
>!AFDEKeyStore	28.30
>!AEffaceable!S	1.0
>!ACredentialManager	1.0
>KernelRelayHost	1
|IOUSBHost!F	1.2
>!UHostMergeProperties	1.2
>usb.!UCommon	1.0
>!ABusPower!C	1.0
>!ASEPManager	1.0.1
>IOSlaveProcessor	1
>!AACPIPlatform	6.1
>!ASMC	3.1.9
|IOPCI!F	2.9
|IOACPI!F	1.4
>watchdog	1
@kec.pthread	1
@kec.corecrypto	11.1
@kec.Libm	1

```

## 当前尝试的方法：
### 移除赛门铁克
结果：没解决

### 禁用网络中的“雷雳网桥”
结果：没解决

### 重制 Mac 的 SMC
[如何重制 Mac 的 SMC](https://support.apple.com/zh-cn/HT201295)

结果：没解决

### 重制 Mac 的 NVRAM 或 PRAM
[重置 Mac 上的 NVRAM 或 PRAM](https://support.apple.com/zh-cn/HT204063)

结果：没解决

### 重装系统
[重新安装 macOS](https://support.apple.com/zh-cn/HT204904)

结果：问题解决