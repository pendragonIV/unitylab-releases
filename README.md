# UnityLab Releases

Official release packages for **UnityLab** (Windows 10/11 x64, Unity 6+). Source code is maintained in a private repository.

## Download
- Get the latest `.unitypackage` from **[Releases](https://github.com/pendragonIV/unitylab-releases/releases/latest)**.

## Quick Install
1. Open your Unity 6 project and import `UnityLab-<version>-protected.unitypackage` (**Assets > Import Package > Custom Package...**).
2. UnityLab installs its tools automatically into `%LOCALAPPDATA%\UnityLab` (no Node.js or .NET installation required).
3. Copy your **Machine ID** (`ULM-XXXX-XXXX-XXXX`) from the **UnityLab** window (**Tools > UnityLab > Open UnityLab**), obtain your signed `license.json`, and click **Choose license.json...**.
4. Connect your AI coding assistant (Claude Code, Codex, Antigravity, Cursor) or use `.\unitylab.cmd` from the project folder.

## Updating
Once installed, UnityLab notifies you when a signed update is available: click **Update now** in the UnityLab window or run `.\unitylab.cmd update`.
