# Hackintosh OpenCore EFI — Huawei MateBook D14 (i5-1155G7 / Wi-Fi AX201)

Bộ EFI **OpenCore 1.0.9 RELEASE** được dựng sẵn cho **Huawei MateBook D14 (Intel Core i5-1155G7, Tiger Lake-U, Iris Xe 80EU, Wi-Fi 6 AX201)**, hỗ trợ **macOS Sonoma 14.8.9 / Sequoia 15.8.x / Tahoe 26.7+**.

> **⚠️ Quan trọng:** Bộ EFI này được cấu hình dựa trên đặc điểm phần cứng chung của dòng MateBook D14 Gen 11 (bo mạch `BOD-WXX9` / Insyde H2O, Tiger Lake `PC00`/`PR00`, Goodix I2C touchpad, AX201 CNVi). Bạn nên **chạy thử từ USB trước** khi chép vào EFI ổ cứng.

---

## 1. Tình trạng phần cứng dự kiến

| Thành phần | Trạng thái | Ghi chú |
| --- | --- | --- |
| CPU (`i5-1155G7` 4C/8T) | ✅ Hoạt động | Native XCPM qua `SSDT-PLUG.aml` (`\_SB.PR00`) |
| GPU (`Intel Iris Xe` 80EU) | ⚠️ Cần cài `.pkg` sau khi boot | Dùng **WhateverXe 0.9.0** + **AMFIAnchor 0.1.2**. **Bắt buộc cài `WhateverXe-Graphics-0.4.6.pkg`** sau khi vào macOS để có tăng tốc Metal/OpenGL/H.264/HEVC |
| Độ sáng màn hình | ✅ Hoạt động | `SSDT-PNLF.aml` (`_UID = 19` cho Tiger Lake) + `BrightnessKeys.kext` |
| Wi-Fi (`Intel AX201`) | ✅ Hoạt động + AirDrop | `ForbiddenItlwm v0.7.0-beta.4` (đã tách theo kernel `Sonoma` / `Sequoia` / `Tahoe`). Tùy bản build macOS mà AirDrop hoạt động hai chiều |
| Bluetooth (`Intel AX201`) | ✅ Hoạt động | `IntelBluetoothFirmware 2.4.0` + `BlueToolFixup 2.7.3` + `BTLEAdvFixup 0.9.13` (đã tắt `IntelBTPatcher` để tránh xung đột với `BTLEAdvFixup`) |
| Bàn phím | ✅ Hoạt động | `VoodooPS2Controller` + `VoodooPS2Keyboard` |
| Touchpad (Goodix I2C `GXTP7863`) | ✅ Hoạt động | `VoodooI2C` + `VoodooI2CHID` + `SSDT-XOSI` + `-vi2c-force-polling` |
| Pin / Sạc | ✅ Hoạt động | `SMCBatteryManager` + `ECEnabler` (giữ nguyên `H_EC` gốc) |
| USB | ⚠️ Tạm dùng map chung | `USBToolBox` + `UTBDefault.kext` — **nên tự map lại bằng USBToolBox trên Windows** |
| Âm thanh nội bộ | ❌/⚠️ Tùy SKU | Đa số MateBook D14 Gen 11 dùng **Everest ESSX8336** (Intel I2C SST) **không được AppleALC hỗ trợ** → không có loa/mic tích hợp (âm thanh qua **Bluetooth / USB / HDMI** vẫn chạy bình thường). Nếu máy bạn dùng Realtek `ALC256`, hãy thêm `alcid=11` (hoặc `13`, `21`, `66`) vào `boot-args` |
| Cảm biến vân tay (Goodix) | ❌ Không hỗ trợ | Không có driver cho macOS |
| Sleep / Wake | ⚠️ Thử nghiệm | Hỗ trợ sleep trên WhateverXe vẫn đang ở mức experimental |
| FairPlay DRM | ❌ Không hỗ trợ | Hạn chế hiện tại của WhateverXe (Apple TV+/Netflix trên Safari có thể không phát) |

---

## 2. Phiên bản thành phần trong EFI

- **OpenCore**: `1.0.9` RELEASE (`ocvalidate`: **No issues found**)
- **Lilu**: `1.7.3`
- **AMFIAnchor**: `0.1.2` + `AMFIAnchorInjector.kext` `1.0.0` (từ `b00t0x/AMFIAnchor`)
- **WhateverXe**: `0.9.0` (KHÔNG dùng chung với `WhateverGreen.kext`!)
- **VirtualSMC**: `1.3.9` (`SMCBatteryManager`, `SMCLightSensor`, `SMCProcessor`, `SMCSuperIO`)
- **ECEnabler**: `1.0.6`
- **NVMeFix**: `1.1.4`
- **RestrictEvents**: `1.1.6`
- **AppleALC**: `1.9.9` *(**tắt mặc định** trong `v1.0.1`: đa số MateBook D14 Gen 11 dùng `ESSX8336` không hỗ trợ, đồng thời giúp tiết kiệm vùng nhớ trampoline 4 KB dùng chung của Lilu — xem [WhateverXe #397](https://github.com/b00t0x/WhateverXe/issues/397))*
- **BrightnessKeys**: `1.0.3`
- **USBToolBox**: `1.2.0` + `UTBDefault.kext` `1.0`
- **VoodooPS2Controller**: `2.3.7` (chỉ bật `VoodooPS2Keyboard.kext`)
- **VoodooI2C**: `2.9.1` (`VoodooI2CServices`, `VoodooGPIO`, `VoodooInput`) + `VoodooI2CHID` `1.0`
- **IntelBluetoothFirmware**: `2.4.0` + **IntelBTPatcher** `2.4.0` (để **tắt**) + **BlueToolFixup** `2.7.3`
- **ForbiddenItlwm**: `0.7.0-beta.4` (riêng 3 bản: `Sonoma` `23.4–23.99`, `Sequoia` `24.2–24.99`, `Tahoe` `25.0–25.99`)
- **BTLEAdvFixup**: `0.9.13` (riêng 3 bản tương ứng theo Darwin kernel)
- **Drivers**: `HfsPlus.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi`, `ToggleSipEntry.efi`
- **Tools**: `OpenShell.efi`, `CleanNvram.efi`, `ControlMsrE2.efi` *(bấm `Space` ở menu OpenCore để xem)*

### Hai file cấu hình có sẵn (`EFI/OC/`)
- **`config-install.plist`** *(dùng khi cài đặt macOS & debug)*: đã thêm Ice Lake CPUID spoof (`0x706E5`), thêm **`-wexoff`** (tắt `WhateverXe` khi cài để tránh panic/màn đen), tắt tạm các kext phụ (`AppleALC`, `RestrictEvents`, `BTLEAdvFixup`, `SMCSuperIO`, `SMCLightSensor`, `BrightnessKeys`).
- **`config.plist`** *(dùng hàng ngày sau khi cài `WhateverXe-Graphics-0.4.6.pkg`)*: bật đầy đủ `WhateverXe`, `BTLEAdvFixup` (AirDrop) và spoof CPUID Ice Lake (`Cpuid1Data = E5060700000000000000000000000000`, `Cpuid1Mask = FFFFFFFF000000000000000000000000`).

### ACPI SSDTs (biên dịch sạch bằng `iasl`)
1. `SSDT-AWAC.aml` — tắt đồng hồ AWAC (`STAS = 1`), bật lại RTC0
2. `SSDT-EC-USBX.aml` — tạo `EC` giả (`ACID0001`) dưới `\_SB.PC00.LPCB` (giữ nguyên `H_EC`) + `USBX` cấp nguồn USB
3. `SSDT-PLUG.aml` — bật XCPM `plugin-type = 1` trên `\_SB.PR00`
4. `SSDT-PNLF.aml` — điều khiển độ sáng cho Tiger Lake (`0x9A49` / `0x9A40` / `0x9A78` → `_UID = 19`)
5. `SSDT-SBUS-MCHC.aml` — thêm `MCHC` và `BUS0` trên `\_SB.PC00`
6. `SSDT-ALS0.aml` — cảm biến ánh sáng ảo `ACPI0008`
7. `SSDT-XOSI.aml` — giả lập `_OSI` Windows (đi kèm patch `_OSI` → `XOSI` trong `config.plist`)

---

## 3. Yêu cầu phiên bản macOS

Theo `WhateverXe 0.9.0` + `WhateverXe-Graphics 0.4.6`:
- **Sonoma**: `14.8.9`
- **Sequoia** *(khuyên dùng)*: `15.8.x`
- **Tahoe**: `26.7` trở lên

---

## 4. Thiết lập BIOS MateBook D14 (nhấn `F2` khi khởi động)

- **Secure Boot**: `Disable`
- **Fast Boot**: `Disable` (nếu có)
- **Boot Mode**: UEFI
- Nếu có các tùy chọn nâng cao (một số BIOS Huawei ẩn): SATA/Storage = `AHCI`, VT-d = có thể bật (EFI đã bật `DisableIoMapper = true`).
- **`CFG Lock` (`MSR 0xE2`)**:
  - Bạn có thể nhấn `Space` ở menu OpenCore và chọn **`ControlMsrE2`** để kiểm tra thực tế máy đang khóa (`Locked`) hay mở (`Unlocked`).
  - Nếu **khóa (`Locked`)**: giữ `AppleXcpmCfgLock = true` (mặc định trong EFI).
  - Nếu **đã mở (`Unlocked`)** qua `modGRUBShell`/`RU.efi`: đổi `AppleXcpmCfgLock = false`.
- **`DVMT Pre-Allocated`**: EFI đang bật sẵn `-igfxdvmt` + `framebuffer-stolenmem = 0000C003` cho mức an toàn 60MB. Tuy nhiên `-igfxdvmt` **không thực sự tăng vùng nhớ BIOS cấp** — nếu gặp panic với `WhateverXe-Graphics-0.4.6.pkg`, hãy xem mục 6 bên dưới.

---

## 5. Các bước cài đặt & Post-Install

1. **Chép thư mục `EFI`** vào phân vùng EFI (FAT32) của USB cài macOS.
2. **Khi cài macOS lần đầu**, đổi tên `config.plist` → `config-daily.plist` và `config-install.plist` → `config.plist` để boot cài ổn định với `-wexoff` và Ice Lake CPUID spoof.
3. **Đổi SMBIOS riêng trước khi đăng nhập Apple Account / iCloud**:
   - Đã tạo sẵn bộ `MacBookPro16,2` hợp lệ để bạn test boot ngay, nhưng bạn nên dùng `GenSMBIOS` hoặc `macserial` tạo mới `SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` nếu định dùng lâu dài.
4. **Cài đặt macOS** bình thường (lúc trong bộ cài UI chưa có tăng tốc 3D nên hơi giật — bình thường!).
5. **Kích hoạt tăng tốc đồ họa Iris Xe (bắt buộc)**:
   - Sau khi vào màn hình macOS lần đầu, tải và chạy **`WhateverXe-Graphics-0.4.6.pkg`** từ GitHub:
     https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6
   - Đổi lại `config-daily.plist` → `config.plist` (giữ bản `config-install.plist` dự phòng trên USB!).
   - Khởi động lại máy sau khi cài xong.
   - *(SIP đã được đặt sẵn `csr-active-config = 03080000` (`0x803`) theo đúng yêu cầu của WhateverXe).*
6. **Kiểm tra AMFIAnchor** (trong Terminal):
   ```bash
   ioreg -r -c AMFIAnchor -l
   ```
   Kiểm tra `InstallStatus = 1` và `LoadedAnchors` có giá trị.
7. **Kiểm tra Wi-Fi & AirDrop** (trong Terminal):
   ```bash
   ioreg -l -w0 | grep -E '"ItlwmAWDL(InterfaceBuild|BuildCheck)"|"ITLAWDLCoex(Added|Channel|CountryLearned)"'
   ```
8. **Map USB chuẩn cho máy bạn**:
   - Chạy `USBToolBox` trên Windows để xuất `UTBMap.kext`, rồi thay thế `UTBDefault.kext` trong `EFI/OC/Kexts/` và `config.plist`.
9. **Khi đã ổn định**: có thể xóa `-v` khỏi `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args` để boot không hiện dòng chữ.

---

## 6. Xử lý lỗi thường gặp

- **Panic khi boot bộ cài với `CFG Lock`**:
  - Đảm bảo **`Kernel → Emulate → Cpuid1Data = E5060700000000000000000000000000`** và **`Cpuid1Mask = FFFFFFFF000000000000000000000000`** (đã fix sẵn trong `v1.0.1`).
  - Dùng **`ControlMsrE2`** (nhấn `Space` ở menu OpenCore) để xác nhận `CFG Lock` đang `Locked` (`AppleXcpmCfgLock = true`) hay `Unlocked` (`AppleXcpmCfgLock = false`).
  - Nếu vẫn đứng ở `EXITBS:START`, thử đổi lần lượt `Booter → Quirks → DevirtualiseMmio = false` hoặc `SetupVirtualMap = false`.
- **Panic sau khi cài `WhateverXe-Graphics-0.4.6.pkg`**:
  - Theo [WhateverXe #387](https://github.com/b00t0x/WhateverXe/issues/387), nếu panic ở `wrapTGLAcceleratorStart` / `IntelAccelerator::start` → nguyên nhân phổ biến nhất là **DVMT Pre-Allocated mặc định 60/64 MB quá thấp** (`-igfxdvmt` không thực sự tăng bộ nhớ firmware). Khi đã tăng DVMT lên **96 MB hoặc 128 MB** trong BIOS/NVRAM thì hết panic (lúc đó bỏ `-igfxdvmt` và 2 dòng `framebuffer-*`).
  - Boot tạm bằng **`-wex-noaccel`** (chỉ tắt tăng tốc 3D để lấy log panic) hoặc **`-wexoff`** / `config-install.plist` (tắt hẳn `WhateverXe`).
  - Theo [WhateverXe #397](https://github.com/b00t0x/WhateverXe/issues/397), nếu dùng quá nhiều plugin Lilu có thể tràn vùng trampoline 4 KB dùng chung → trong `v1.0.1` đã tắt sẵn `AppleALC.kext`, và bạn có thể tắt tạm `BTLEAdvFixup-*.kext` / `RestrictEvents.kext` để test.
- **Màn hình laptop bị đen ngay sau khi logo táo chuyển vào desktop (WhateverXe)**:
  - Thêm **`-wex-tgl-edp-keep`** vào `boot-args`.
- **Không muốn dùng AirDrop / gặp lỗi Bluetooth LE với `BTLEAdvFixup`**:
  - Xóa `-btleadv` khỏi `boot-args`, tắt `BTLEAdvFixup-*.kext`, và bật lại `IntelBTPatcher.kext`.
- **Trước khi cập nhật macOS (OTA update)**:
  - Tạm xóa `-btleadv` khỏi `boot-args` và tắt `BTLEAdvFixup-*.kext` (và `BlueToolFixup.kext` nếu update báo lỗi). Sau khi update xong, kiểm tra lại bản build macOS mới có tương thích với `WhateverXe` / `ForbiddenItlwm` chưa rồi mới bật lại.
- **Kiểm tra máy có âm thanh Realtek hay ESSX8336 (trên Windows)**:
  - Mở `Device Manager` → `Sound, video and game controllers` → xem Hardware ID:
    - Nếu là `VEN_10EC&DEV_0256` (Realtek ALC256): bật lại `AppleALC.kext` và thêm `alcid=11` (hoặc `13`, `21`, `66`) vào `boot-args`.
    - Nếu là `ESSX8336` / `Intel Smart Sound`: không hỗ trợ loa/mic trong macOS; hãy dùng tai nghe Bluetooth, USB DAC/USB headset, hoặc âm thanh qua HDMI.
- **Touchpad không nhạy / không chạy**:
  - Đảm bảo `-vi2c-force-polling` đang có trong `boot-args`. Về sau có thể dump DSDT để pin GPIO thay cho chế độ polling.
- **Không nhận ổ NVMe khi cài đặt**:
  - Nếu máy dùng SSD kén macOS (một số dòng Samsung PM981a/PM991/SK Hynix/Micron), kiểm tra lại bằng cách thay SSD tương thích hoặc thêm tùy chỉnh NVMe phù hợp.
