# XiaoaiOpt

XiaoaiOpt restores the Super XiaoAI voice-input option for the HyperOS 4 navigation-bar handle double-tap gesture. It preserves the text-input option and starts the original XiaoAI voice-input flow. On supported devices, the native handle glow and PowerWake ring are shown together.

## Compatibility

Validated on Redmi K70 Ultra with HyperOS OS4.0.2.0.XNNCNXM, System Launcher RELEASE-8.01.02.9259, and Super XiaoAI 8.3.50.9319. Other HyperOS builds may use different internal APIs.

Requires LSPosed with modern Xposed API 102 and support for native launcher injection.

## Setup

1. Install the APK as a regular Android app.
2. Enable XiaoaiOpt in LSPosed.
3. Select System Launcher (`com.miui.home`) and Super XiaoAI (`com.miui.voiceassist`) as scopes, then reboot.
4. Open Settings > Desktop > System navigation > Double-tap gesture handle and choose Super XiaoAI voice input.

Choose Text input to restore the original keyboard behavior. Before disabling the module, select Text input and reboot after disabling it.

## Support

Source code, downloads, and issue tracking: https://github.com/PDSB001/XiaoaiOpt
