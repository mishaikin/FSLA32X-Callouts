# FSLA32X Callouts

**1.0.1 · Windows x64 · Freeware for personal flight simulation**

Hear **100 knots**, **V1** and **Rotate** during takeoff in the Flight Sim Labs A321 for Microsoft Flight Simulator 2024. The app reads V1, VR and V2 from the aircraft's MCDU. It uses indicated airspeed from FSUIPC7 to time the calls. V2 is displayed for reference.

### [▶ Watch the video demonstration on YouTube](https://youtu.be/CzL6NYyNyuk)
  
   
   
![The app and the aircraft's PERF TAKEOFF page both show V1 139, VR 144 and V2 150 kt](images/live.png)

[English guide](guides/README-EN.txt) · [Ръководство на български](guides/README.txt) · [Freeware terms](FREEWARE.md) · [Release history](CHANGELOG.md)

*Screenshots show the 1.0.0 interface. The controls are unchanged in 1.0.1.*

## Before you fly

Use Windows x64 with .NET Framework 4.8, [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and [FSUIPC7](https://www.fsuipc.com/) on the simulator PC. Version 1.0.1 supports the FSLabs A321 and A321-SL with CFM or IAE engines. The FSLabs MCDU web interface must be available.

No MSFS SDK is required. Callouts loads SimConnect_internal.dll directly from the running simulator. Neither SimConnect DLL is included. The Microsoft Store/Xbox installation was tested in the simulator with 1.0.1-alpha1. Steam discovery was checked with simulated libraries and manifests only.

1. Use **FSLA32X-Callouts-1.0.1-win-x64.zip** attached to **Releases**. GitHub's automatic source archives contain documentation and screenshots only.
2. Extract the complete package into a writable folder outside MSFS Community. Keep the files together and run **FSLA32X Callouts.exe**.
3. Choose your audio output. Start at low volume and use the three **Test** buttons. Leave **V1** unchecked if the aircraft already announces it.
4. With the aircraft on the ground below 45 kt, use cockpit or external view and let the simulator run. Allow about 20 seconds for the initial check, plus connection time.
5. Enter your simulated takeoff speeds on **PERF TAKEOFF**. Wait for **LIVE** and compare the values with the MCDU before starting the roll.

| Display | What it means |
| --- | --- |
| LIVE | Two consecutive valid readings agree. |
| HELD | The last confirmed values are retained while you view another page. Return to PERF TAKEOFF after edits. |
| LOCKED | At 60 kt the app fixes the confirmed speeds for this roll and closes its MCDU reader. |

## Two right-click menus

**Right-click the dark background inside the window** to pause or resume monitoring, or open **MCDU connection...**. Pausing clears the current session. It does not pause MSFS.

![The hidden menu on the window background](images/window-menu.png)

Leave **Automatic (this computer)** enabled for a local setup. The default port is 8080. The screenshot shows manual mode with an empty address field. Use it only to specify a trusted host.

![MCDU connection dialog with automatic detection unchecked and port 8080](images/mcdu.png)

**Right-click the tray icon** to show the window on the primary display, refresh voice packs or exit. A single left click brings the window back. Enable **Start with Windows** only from the permanent installation.

## Voices

The built-in **Classic Airbus style** callouts were generated with OpenAI Sound and digitally processed for FSLA32X Callouts. They use a synthetic voice. No one’s voice was cloned, and no original Airbus, Flight Sim Labs or Fenix audio recordings are included.

To add your own recordings, create a folder next to the executable as shown below.

```text
Voices/
  My Voice/
    100-knots.wav
    V1.wav
    Rotate.wav
```

Use uncompressed mono PCM WAV, 22,050 Hz, 16 bit. Choose **Refresh voice packs** from the tray, select **My Voice** and test each call. Missing or unsupported clips fall back to the built-in voice. Use recordings you have permission to use.

## Support and credits

Use **Issues** to report a problem. Include the app version, aircraft variant, status and steps to reproduce it. Remove addresses, account names and other personal details from screenshots and logs.

OpenAI Codex assisted with development, tests and documentation. This repository contains user documentation and screenshots. The application source remains private.

**For desktop simulation only.** Never use this software for real aircraft operations, training or safety decisions. Verify simulated speeds yourself. Calls can be missed, repeated or delayed.

Microsoft Flight Simulator 2024 © Microsoft Corporation. The FSLA32X Callouts screenshots were created under Microsoft's [Game Content Usage Rules](https://www.xbox.com/en-US/developers/rules) using assets from Microsoft Flight Simulator 2024, and are not endorsed by or affiliated with Microsoft.

Flight Sim Labs aircraft imagery belongs to its respective rights holders. This independent project is not sponsored or endorsed by Airbus, Flight Sim Labs, Microsoft, the FSUIPC developers or OpenAI.
