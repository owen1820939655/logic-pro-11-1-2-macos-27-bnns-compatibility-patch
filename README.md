# Logic Pro 11.1.2 BNNS compatibility patch

This patch is intended to address the missing BNNSGraphGetSize symbol when Logic Pro 11.1.2 (build 6162) starts on macOS 27. It creates a patched copy of the app; it does not modify macOS or the original app.

It targets the tested 11.1.2 build and checks the original framework hash. Other Logic versions require separate adaptation.

Static patch and signing checks passed, and the patched app launched on the tested Mac. Audio and ML functionality and project stability remain unverified.

Based on the 11.2.2 patch by AlJazariEngineering: https://github.com/AlJazariEngineering/logic-pro-11-macos-27-bnns-fix
