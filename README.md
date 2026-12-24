# redroid-rk3588
_Redroid images for Rockchip RK3588 series SoC_  
[zh_CN(简体中文)](./README_zh.md)  

<p align="center">
  <img src="https://github.com/user-attachments/assets/43c235f7-b3e5-42e9-a0d5-d81f528fc490" width="45%" alt="LineageOS 24">
  &nbsp;
  <img src="https://github.com/user-attachments/assets/0a8f0690-1e5a-40e4-bb00-39a1105364d3" width="45%" alt="LineageOS 20">
  <br>
  <em>LineageOS 24</em>
  &nbsp;&nbsp; | &nbsp;&nbsp;
  <em>LineageOS 20</em>
</p>

## Supported Versions

### LineageOS (user build)
- `LineageOS 20 (lineage-20), Android 13`
- `LineageOS 24 (lineage-24), Android 17`

AOSP builds [here](#deprecated-builds)
## Supported Features 
- `GPU` (Mali-G610) accelerated (SW render not available)
- `Gapps`
- `Magisk` (custom [daemon](https://github.com/CNflysky/Magisk))
- `surfaceflinger` patched for disabling `FLAG_SECURE`
- `Fake WiFi`
- `scrcpy physical keyboard/mouse emulation` support
- `ADB TLS` support
- `IPv6` support
- Virtual battery (LOS 24 only)

## Tested Devices

- `Orange Pi 5 Plus w/16G RAM`, OS `Armbian Server` (`Debian 12 "Bookworm"`) with `Armbian 5.10.160` kernel (Customized), Docker version 20.10.24(`docker.io`).
- `Orange Pi 5 Plus w/16G RAM`, OS `Ubuntu Rockchip` (`Ubuntu 22.04 "Jammy" Gnome Desktop`) with `5.10.0-1009-rockchip` kernel (Stock), Docker version 27.0.3(`docker-ce`).
- `Orange Pi 5 w/8G RAM`, OS `Armbian Desktop` (`Debian 12 "Bookworm" XFCE Desktop`) with `Armbian 5.10.160` kernel (Customized), Docker version 20.10.24(`docker.io`).
- `Orange Pi 5 Plus w/16G RAM`, OS `Armbian Server` (`Debian 12 "Bookworm"`) with `Armbian 6.1.75` kernel (Customized), Docker version 20.10.24(`docker.io`).
- `Orange Pi 5 Plus w/16G RAM`, OS `Armbian Server` (`Debian 12 "Bookworm"`) with `Armbian 6.1.84` kernel (Customized), Docker version 20.10.24(`docker.io`).
- `Orange Pi 5 Plus w/16G RAM` ，OS `Armbian Server`（`Debian 13 "Trixie"`）with `Armbian 6.1.115` (Stock)，Docker version `26.1.5+dfsg1`（`docker.io`）.

## Prerequisites
- Kernel version `Armbian vendor kernel for rk35xx (linux-image-vendor-rk35xx)`
- Mali CSF GPU kernel driver
- Mali CSF firmware in `/lib/firmware/`
- `CONFIG_PSI=y`
- `CONFIG_ANDROID_BINDERFS=y` 
- `DMA-BUF` device support

You can run `envcheck.sh` script to check them.

## Deploy
> [!CAUTION]
> **BACK UP YOUR PRECIOUS DATA BEFORE CHANGING ANDROID VERSION!!!**
### Using docker compose: 

#### Clone this repo: 

```bash
git clone https://github.com/CNflysky/redroid-rk3588.git --depth 1
cd redroid-rk3588
```

##### For docker-ce: 

```bash
docker compose up -d
```

##### For docker.io: 

```bash
sudo apt install docker-compose
docker-compose up -d
```

### Manual: 

```bash
docker run -d -p 5555:5555 -v ~/redroid-data:/data --restart unless-stopped --name redroid --privileged cnflysky/redroid-rk3588:lineage-24 androidboot.redroid_height=1920 androidboot.redroid_width=1080
```

## Arguments

| Argument | Description | Default |
| --- | --- | --- |
| `androidboot.redroid_fps` | set fps, range (1,120) | 60 |
| `androidboot.redroid_magisk` | enable magisk | 0 |
| `androidboot.redroid_fake_wifi` | enable fake WiFi | 0 |
| `androidboot.redroid_fake_wifi_ssid` | set fake WiFi ssid | FakeWiFi |
| `androidboot.redroid_fake_wifi_bssid` | set fake WiFi bssid | 66:55:44:33:22:11 |
| `androidboot.redroid_fake_wifi_mac` | set fake WiFi mac address | 11:22:33:44:55:66 |
| `androidboot.redroid_fake_wifi_speed` | set fake WiFi speed(Mbps) | 866 |
| `ro.adb.secure` | enable ADB authentication | 1 |
| `androidboot.redroid_create_secure_display` | create secure display by default | 1 |
| `androidboot.redroid_enable_input_subsys` | enable input subsystem | 0 |
| `androidboot.redroid_power` | Set power status (LOS24 only) | 1 |
| `androidboot.redroid_battery_level` | Set battery level (LOS24 only) | 100 |
| `androidboot.redroid_gles` | Use GLES backend (LOS 24 only) | 0 |

(0 = disable, 1 = enable)

## Documentation
[Google Play Certification](https://github.com/CNflysky/redroid-rk3588/wiki/en:-Google-Play-Certification)  
[Enable ADB authentication](https://github.com/CNflysky/redroid-rk3588/wiki/en:-Enable-ADB-authentication)  
[App compatibility list](https://github.com/CNflysky/redroid-rk3588/discussions/8)  
[Switch device type](https://github.com/CNflysky/redroid-rk3588/wiki/en:-Switch-device-type)  
[scrcpy physical keyboard/mouse emulation](https://github.com/CNflysky/redroid-rk3588/wiki/en:-scrcpy-physical-keyboard-mouse-emulation)

## Deprecated builds
### AOSP (userdebug build)
**Note: AOSP builds are no longer maintained. Special DMA-BUF device is required to run these images.**
- `Android 12(12.0.0-latest)`
- `Android 13(13.0.0-latest)`
