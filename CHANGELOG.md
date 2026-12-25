# Changelog Android 17: POCO X7 Pro / Redmi Turbo 4 (rodin)

## 25/12/2026

### ROM source

- GameSpace: Material 3 Expressive redesign with coverflow library, mini media player, compact paged quick tiles, reorderable system toggles, sidebar button, and card-based Quick Start Apps picker
- GameSpace: migrated screen recording to ScreenRecordingService, fixed callback lifecycles, and kept the record button hidden in the collapsed game bar
- Settings: Game Space entry now opens the GameSpace library activity
- Launcher3/Settings/Frameworks: added At a Glance to the first home screen with OmniJaws weather, plus Weather settings entry and icon
- Frameworks: imported OmniJawsClient
- Frameworks/SystemUI: reworked lock gesture with double swipe and auto-relock, and fixed lock gesture for secondary users
- SystemUI: fixed crashes from dead screen recording service callbacks
- Sidebar: allowed system apps to open the sidebar from the GameSpace game bar
- Build: tracked GameSpace and OmniJaws under Zeyy-Playground, built both packages, and replaced the default wallpaper
- Settings/Frameworks/SettingsLib: added Game Space support with Lineage branding, framework integration, and Settings entry (Settings > Apps)
- Settings/Frameworks: added Ignore window secure flags toggle for screenshots and screen recording (Settings > Security & privacy > More security & privacy)
- SettingsIntelligence: moved search bar to bottom and made it follow the IME
- SystemUI: fixed Quick Settings data usage tile settings compile
- Frameworks: optimized WMS property and settings reads with observer and caching
- Build: tracked SettingsIntelligence under Zeyy-Playground
- Settings/Frameworks/AV: added Multi audio focus toggle and per-app volume control (Settings > Sound & vibration > Audio)
- Settings/SystemUI/Frameworks: added Now Playing (Settings > Sound & vibration > Audio) with lock screen recognition, history, and PixelNowPlaying app
- Settings/SystemUI: added Quick Settings data usage with separate Wi-Fi and mobile data usage and a configurable 1 day, 2 days, or 1 month reset cycle (Settings > System > Quick settings)

### Device side

- KernelManager: Card sliders and compact header
- KernelManager: Match GameBar expressive styling
- KernelManager: Restore saved CPU range on reopen

## 20/12/2026

### ROM source

- Launcher3: added LMOFreeform shortcut in recents task menu
- Launcher3: added Clear all action to overview
- Launcher3: added floating Material 3 Expressive All Apps search bar
- Added LMOFreeform floating windows and Sidebar
- LMOFreeform: gesture pill controls, resize-to-pin, header animations, rounded corners, secure content, max refresh rate, and landscape tuning
- Sidebar: swipe/tap gestures, per-app auto-enable, predicted apps toggle, width slider, GameSpace auto-hide, and secondary-user disable
- Sidebar: Material 3 Expressive customization UI and Settings > Apps dashboard integration
- Settings: Material 3 Expressive Android version screen with hardware specs
- Settings: floating bottom pill search bar
- Settings: refresh rate selector with VRR toggle
- Settings: Play Integrity spoofing menu with PIF picker and keybox management under System
- Settings: fixed legacy UDFPS enrollment button overlap
- Settings/SystemUI: added Hide QS on secure lockscreen toggle
- Settings/Frameworks: added three-finger swipe screenshot
- Full Play Integrity spoofing with appcompat overrides and init/SELinux support
- Added TrickyStore keybox providers and EC/ECDSA provider
- PIF: parallel fingerprint fetching
- SystemUI: restyled network traffic monitor as number over unit
- SystemUI: added Data Switch QS tile
- Frameworks: fixed freeform/window handling, rotation resolver crash, implicit split permissions, and AppZygote cleanup
- Camera: restored prebuilt camera compatibility with legacy StreamConfigurationMap constructor and SurfaceListener reverts
- Frameworks: restored UI blurs in thermal states
- Build: whitelisted LMOFreeform and camera2 boot jars; treated vendor/private as release keys
- Build: added conditional ro.product.first_api_level spoofing to 32
- Bionic: added Scudo large-allocation slack property support
- hardware/mediatek: imported VINTF compatibility matrices and fixed MSSI Wi-Fi shipping API overlays

### Device side

- Kernel: updated OSS kernel modules and prebuilt drivers (touch, Wi-Fi, Mali GPU, battery/charging)
- Kernel: refactored prebuilt module layout for system, vendor, vendor ramdisk, and recovery
- Offline charging: fixed charger sepolicy and switched to backlight-drm LED trigger
- Added Kernel Manager in Settings > System with Material 3 Expressive UI, per-cluster CPU frequency/governor controls, and GPU stats
- Kernel Manager: apply on boot, reset to defaults, config file with sysfs fallback, and saved CPU range restore
- MIUI Camera: updated to Leica Camera 6.7 standalone
- Xiaomi Parts: added Special features dashboard for GameBar, High Touch Polling Rate, Core Control, and Clear speaker
- Core Control: manual CPU core toggling with at least two little cores online
- Clear speaker: 30-second cleanup audio with audio HAL signal
- Default device name follows HyperOS SKU
- Disabled pocket mode
- Tuned proximity wake and tap-to-wake latency
