# redroid-rk3588
_适用于瑞芯微RK3588系列SoC的redroid镜像。_  
<p align="center">
  <img src="https://github.com/user-attachments/assets/fcbe700d-2210-4164-b451-0127c8c7e10c" width="45%" alt="LineageOS 24">
  &nbsp;
  <img src="https://github.com/user-attachments/assets/15f694fc-8111-4069-bb99-35532bc8df7e" width="45%" alt="LineageOS 20">
  <br>
  <em>LineageOS 24</em>
  &nbsp;&nbsp; | &nbsp;&nbsp;
  <em>LineageOS 20</em>
</p>
## 支持安卓版本

### LineageOS 版 (用户构建/user)
- `LineageOS 20 (lineage-20), Android 13`
- `LineageOS 24 (lineage-24), Android 17`

AOSP版请点击[这里](#已废弃的镜像)

## 支持功能
- `GPU` (Mali-G610) 硬件加速 (软件渲染不可用)
- 预装`Gapps`  
- 预装`Magisk` (自定义 [daemon](https://github.com/CNflysky/Magisk))
- 去除`surfaceflinger`限制，可在App中输入密码（不会因安全限制而黑屏）  
- `虚假 WiFi`
- `scrcpy物理键鼠模拟`支持
- `ADB TLS`支持
- `IPv6`支持
- 虚拟电池 (仅LOS 24)

## 测试设备

- `Orange Pi 5 Plus w/16G RAM` ，运行 `Armbian 服务器版`（`Debian 12 "Bookworm"`） ，内核版本 `Armbian 5.10.160` （自定义内核），Docker版本`20.10.24`（`docker.io`）。 
- `Orange Pi 5 Plus w/16G RAM` ，运行 `Ubuntu Rockchip` (`Ubuntu 22.04 "Jammy" Gnome 桌面`) ，内核版本 `5.10.0-1009-rockchip` （默认内核），Docker版本`27.0.3`（`docker-ce`）。
- `Orange Pi 5 w/8G RAM` ，运行 `Armbian 桌面版`（`Debian 12 "Bookworm" XFCE 桌面`） ，内核版本 `Armbian 5.10.160` （自定义内核），Docker版本`20.10.24`（`docker.io`）。 
- `Orange Pi 5 Plus w/16G RAM` ，运行 `Armbian 服务器版`（`Debian 12 "Bookworm"`） ，内核版本 `Armbian 6.1.75` （自定义内核），Docker版本`20.10.24`（`docker.io`）。  
- `Orange Pi 5 Plus w/16G RAM` ，运行 `Armbian 服务器版`（`Debian 12 "Bookworm"`） ，内核版本 `Armbian 6.1.84` （自定义内核），Docker版本`20.10.24`（`docker.io`）。 
- `Orange Pi 5 Plus w/16G RAM` ，运行 `Armbian 服务器版`（`Debian 13 "Trixie"`） ，内核版本 `Armbian 6.1.115` （默认内核），Docker版本`26.1.5+dfsg1`（`docker.io`）。 

## 系统要求
- 内核版本 `Armbian vendor kernel for RK35XX (linux-image-vendor-rk35xx)`
- Mali CSF GPU 内核驱动
- Mali 固件，置于`/lib/firmware/`下
- `CONFIG_PSI=y`
- `CONFIG_ANDROID_BINDERFS=y`  
- `DMA-BUF`设备支持  

你可以运行`envcheck.sh`来检查这些要求。

## 部署
> [!CAUTION]
> **切换版本前务必备份数据！！！**
### 使用docker-compose：

#### 克隆项目：

```bash
git clone https://github.com/CNflysky/redroid-rk3588.git --depth 1
cd redroid-rk3588
```

##### 使用docker-ce：
```bash
docker compose up -d
```
##### 使用docker.io：
```bash
sudo apt install docker-compose
docker-compose up -d
```

### 手动运行：
```bash
docker run -d -p 5555:5555 -v ~/redroid-data:/data --restart unless-stopped --name redroid --privileged cnflysky/redroid-rk3588:lineage-24 androidboot.redroid_height=1920 androidboot.redroid_width=1080
```

其中，`-v` 参数值 `~/redroid-data:/data` 中冒号前的部分`~/redroid-data` 代表你要在宿主机的哪个位置存放安卓容器内的`用户数据`(也就是`/data`目录)，可以根据自己的需求更改。

## 参数

| 参数 | 描述 | 默认值 |
| --- | --- | --- |
| `androidboot.redroid_fps` | 设置刷新率, 取值范围 (1,120) | 60 |
| `androidboot.redroid_magisk` | 是否启用 Magisk | 0 |
| `androidboot.redroid_fake_wifi` | 是否启用虚假 WiFi | 0 |
| `androidboot.redroid_fake_wifi_ssid` | 设置虚假 WiFi SSID | FakeWiFi |
| `androidboot.redroid_fake_wifi_bssid` | 设置虚假 WiFi BSSID | 66:55:44:33:22:11 |
| `androidboot.redroid_fake_wifi_mac` | 设置虚假 WiFi MAC 地址 | 11:22:33:44:55:66 |
| `androidboot.redroid_fake_wifi_speed` | 设置虚假 WiFi 速度(Mbps) | 866 |
| `ro.adb.secure` | 是否启用ADB调试授权认证 | 1 |
| `androidboot.redroid_create_secure_display` | 是否创建安全显示器 | 1 |
| `androidboot.redroid_enable_input_subsys` | 是否启用input子系统 | 0 |
| `androidboot.redroid_power` | 设置充电状态(仅 LOS 24) | 1 |
| `androidboot.redroid_battery_level` | 设置电池电量 (仅 LOS 24) | 100 |
| `androidboot.redroid_gles` | 使用GLES渲染后端 (仅 LOS 24) | 0 |


（0代表禁用，1代表启用，留空则应用默认值）

## 文档
[Google Play保护机制认证](https://github.com/CNflysky/redroid-rk3588/wiki/zh:-Google-Play%E4%BF%9D%E6%8A%A4%E6%9C%BA%E5%88%B6%E8%AE%A4%E8%AF%81)  
[启用ADB授权](https://github.com/CNflysky/redroid-rk3588/wiki/zh:-%E5%90%AF%E7%94%A8ADB%E6%8E%88%E6%9D%83)  
[App兼容列表](https://github.com/CNflysky/redroid-rk3588/discussions/8)  
[更改设备类型](https://github.com/CNflysky/redroid-rk3588/wiki/zh:-%E6%9B%B4%E6%94%B9%E8%AE%BE%E5%A4%87%E7%B1%BB%E5%9E%8B)  
[scrcpy物理键鼠模拟](https://github.com/CNflysky/redroid-rk3588/wiki/zh:-scrcpy%E7%89%A9%E7%90%86%E9%94%AE%E9%BC%A0%E6%A8%A1%E6%8B%9F)

## 已废弃的镜像
### AOSP 版 (调试构建/userdebug)
**注意：AOSP 版镜像将不再进行维护。这些镜像还需要特殊的dmabuf设备来运行。**
- `Android 12(12.0.0-latest)`
- `Android 13(13.0.0-latest)`  
