# Xeon CEX Firmware 4.92 🚀

[![Latest Release](https://img.shields.io/github/v/release/team-trixen/Xeon-CEX-FW?style=for-the-badge&color=brightgreen)](https://github.com/team-trixen/Xeon-CEX-FW/releases/latest)
[![PS3 CEX](https://img.shields.io/badge/PS3-CEX%20Hybrid-blue?style=for-the-badge)](https://www.psx-place.com)
[![License: MIT](https://img.shields.io/github/license/team-trixen/Xeon-CEX-FW?style=for-the-badge&color=blueviolet)](LICENSE)
[![Issues](https://img.shields.io/github/issues/team-trixen/Xeon-CEX-FW?style=for-the-badge&color=orange)](https://github.com/team-trixen/Xeon-CEX-FW/issues)

**Xeon CEX Firmware 4.92** - Hybrid-Custom Firmware for PS3 (select CECH-25xx Slims & HEN on 30xx/40xx). Patched HFW with xai_plugin toolbox, coldboot mods, and LV2 enhancements. Flash via standard browser ROP—no hardware needed.[memory:1][memory:2]

## ✨ Features
- 🎵 **Coldboot Audio/Visual**: stereo/multi .ac3 (0.95 OFW style), Release Mode .raf, old black waves [memory:107]
- 🔓 **silk_webkit.sprx**: Browser exploit hook for ROP chains [memory:1]
- 🛠️ **xai_plugin.sprx**: HEN+ toolbox (power, files, PSN safe, debug > standard HEN) [memory:1]
- 🎨 **XMB Icons**: Old PSN icon (XMB & in-game) [memory:107]
- ⚙️ **Kernel**: LV2 patches, HAN enabler compat [memory:4]

## 📋 Compatibility & Risks
| Serial     | Full Flash | HEN Mode |
|------------|------------|----------|
| CECH-25xx | ✅ (minver OK) | ✅ |
| CECH-30xx/40xx | ❌ (NOR/NAND) | ✅ [web:75]

> ⚠️ Backup NAND/NOR. Test/debug only. No PSN guarantee.

## 🚀 Complete Install Guide
### 1. HFW Base (All Models)
- Download 4.92 HFW PUP → FAT32 USB `/PS3/UPDATE/PS3UPDAT.PUP`
- PS3 Recovery: Hold power x2 → Update [web:47]

### 2. Exploit Enabler
- New temp user (delete others)
- Ethernet, DNS 8.8.8.8
- Browser → ps3toolset.com → Clean cookies → **Flash Writer** payload [web:38]

### 3. Flash Xeon
- USB Xeon PUP → Recovery Update
- Reboot: XMB loads xai_plugin/plugins [memory:1]

**Verify**: System Info shows 4.92 Xeon; test coldboot.

## 📥 Downloads
> **[Xeon-CEX-4.92.v1.0.PUP](https://github.com/team-trixen/Xeon-CEX-FW/releases/download/v1.0/Xeon-CEX-4.92.v1.0.PUP)** (SHA256: verify Releases)

## 📜 Full Changelog
1. coldboot_stereo.ac3 / coldboot_multi.ac3 (0.95 OFW sound) [memory:107]
2. Coldboot.raf (Release Mode only) [memory:107]
3. Old black waves (XMB theme) [memory:107]
4. Patched silk_webkit.sprx (exploit hook) [memory:107]
5. Old PSN icon (XMB + in-game) [memory:107]
6. xai_plugin.sprx (HEN+ features, Toolbox replacement) [memory:1]
7. vsh.self version spoof "4.92 Xeon"
8. PSN protection toggle (xai)
9. HDD space unlock + fan control
10. Default "Online Safe" profile

- **Issues**: [New Issue](https://github.com/team-trixen/Xeon-CEX-FW/issues/new)
- **Discuss**: PSX-Place [web:27]

![Xeon XMB](https://via.placeholder.com/1200x675/1a1a1a/ffffff?text=V3N+Xeon+4.92+XMB) <!-- Upload real -->

**V3N / team-trixen** | MIT License | Nov 2025

