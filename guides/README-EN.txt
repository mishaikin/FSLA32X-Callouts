FSLA32X CALLOUTS                                                       1.0.1
User guide  |  Windows x64  |  Microsoft Flight Simulator 2024
============================================================================

For home flight simulation only. Never use this software for real-world
flight operations, navigation, performance calculations or flight training.

FSLA32X Callouts plays "100 knots", "V1" and "Rotate" during a simulated
takeoff. It reads V1, VR and V2 from the FSLabs MCDU and uses indicated
airspeed (IAS) from FSUIPC7 to trigger the enabled calls. V2 is displayed
for cross-checking. There is no separate V2 callout.

TWO RIGHT-CLICK MENUS
---------------------
  Right-click a blank area INSIDE THE MAIN WINDOW for the hidden menu.
  This is where you pause monitoring or change the MCDU connection.

  Right-click the SYSTEM TRAY ICON to show the window, refresh voice
  packs or exit. A single left click brings the window back immediately.

  Quick index
  1  Installation          4  MCDU connection    7  Troubleshooting
  2  First flight          5  Audio and voices   8  Startup and updates
  3  Both menus            6  Status and retry   9  Disclaimer and credits


1. REQUIREMENTS AND INSTALLATION
============================================================================

Use the same Windows PC for Callouts, the simulator and FSUIPC7.

  * Windows x64 with .NET Framework 4.8 or a compatible later 4.x runtime.
  * Microsoft Edge WebView2 Runtime (Evergreen).
  * Microsoft Flight Simulator 2024 and FSUIPC7. Start FSUIPC7 with MSFS.
  * Flight Sim Labs A321 or A321-SL, CFM or IAE, with its MCDU web
    interface available. Other aircraft are outside this release's scope.
  * A working Windows audio output device.

Official downloads, if needed

  .NET Framework 4.8 Runtime
  https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48

  Microsoft Edge WebView2 Runtime
  https://developer.microsoft.com/en-us/microsoft-edge/webview2/

  FSUIPC7
  https://www.fsuipc.com/

Installation

  1. If another copy is running, choose Exit from its tray menu. See
     section 8 before replacing or moving a previous installation.
  2. Download FSLA32X-Callouts-1.0.1-win-x64.zip from the release assets.
     Extract the entire ZIP into a permanent, writable folder outside
     Community, for example C:\FSLA32X-Callouts\. Do not run it in the ZIP.
  3. Check that the release contains these files together.

       FSLA32X Callouts.exe
       Flight.ico
       Reader.js
       Microsoft.Web.WebView2.Core.dll
       Microsoft.Web.WebView2.WinForms.dll
       WebView2Loader.dll
       Show.cmd
       LICENSE.txt
       NOTICE.txt
       FREEWARE.md
       README-EN.txt
       README.txt

     No MSFS SDK is required. Once FSUIPC7 supplies data, Callouts
     locates the running FlightSimulator2024.exe and loads the adjacent
     SimConnect_internal.dll in place. Neither SimConnect DLL is bundled.
     Do not download or copy a DLL into the Callouts folder.

     The Microsoft Store/Xbox version was tested in the simulator.
     Steam discovery checks the registered library and the game manifest
     (App ID 2537590). It has been tested with simulated installations
     only. A simulator update could affect this internal interface.
  4. Double-click FSLA32X Callouts.exe. If the window is hidden, run
     Show.cmd or click the tray icon. Check the hidden icons area by the
     Windows clock if necessary.
  5. Confirm the version in the title bar. Only one copy runs at a time.
     Starting a second copy can bring the first one to the foreground.


2. FIRST FLIGHT
============================================================================

  1. Select your headphones or speakers under AUDIO OUTPUT. Start at a
     low volume and press the three Test buttons one at a time.
  2. Tick the calls you want to hear. On a fresh configuration, 100 KNOTS
     and ROTATE are enabled. V1 is off. Leave V1 off if the aircraft
     already announces it, or you may hear the call twice.
  3. Start MSFS 2024 and FSUIPC7 if they are not running. Load a supported
     FSLabs aircraft. Callouts may also be started before the simulator.
  4. Stay in cockpit or external view, unpaused, on the ground below
     45 kt. Allow about 20 seconds of stable simulator data, plus time
     for the MCDU connection. Monitoring and connection are automatic.
  5. On the aircraft MCDU, open PERF TAKEOFF and enter the V-speeds for
     your simulated flight. Leave the page visible until you see LIVE.
     Callouts reads the displayed entries. It does not calculate them.
     There is no manual speed-entry dialog in this version.
  6. Compare all three values in the window with the current MCDU page.
     If they differ, keep PERF TAKEOFF visible and wait for fresh values.
     Recheck after a runway, weight or performance change.
  7. Leave the window visible or select Minimize to tray. At 60 kt the
     app locks the confirmed speeds and closes the MCDU reader. It then
     uses IAS for the enabled calls. See section 6 for interruptions.

Changing the MCDU page after LIVE can give you HELD. If the application
has not yet seen the speeds, simply opening another page will not supply
them. Return to PERF TAKEOFF before the simulated takeoff roll.


3. HIDDEN WINDOW MENU AND SYSTEM TRAY
============================================================================

Hidden menu on the main window

  Restore the window with one left click on the tray icon. Right-click
  the dark background inside the window, for example beside the speed
  readout. Avoid the title bar, a button or a drop-down list. There is
  no visible menu button. You should see exactly two commands.

  Pause monitoring / Resume monitoring
      Pause monitoring stops simulator and MCDU requests, ends the
      current session and clears its speeds. It does not pause MSFS.
      Right-click the window background again and choose Resume monitoring
      to start a fresh check. Allow about 20 seconds of stable data.
      Monitoring starts enabled each time you launch the application.

  MCDU connection...
      Opens the host and port settings. See section 4.

System tray menu

  Right-click the Callouts icon near the Windows clock.

  Show on primary screen   Restore the window on the primary monitor.
  Refresh voice packs      Rescan Voices after adding or editing a pack.
  Exit                     Save preferences and close the application.

Minimize to tray keeps the app running. Use Exit when you want to stop
it completely or switch versions. Show.cmd also brings the window to the
primary screen when Start minimized is selected.


4. MCDU CONNECTION
============================================================================

The default is Automatic (this computer), port 8080. Callouts checks
127.0.0.1, localhost and the computer's own active Ethernet and Wi-Fi IPv4
addresses. It does not search other computers on the network. A separate
browser window is unnecessary.

To change the port or use a specific host

  1. Right-click the main window background and choose MCDU connection...
  2. For a different local port, leave Automatic (this computer) selected
     and change Port. For a specific host, clear the checkbox.
  3. In Host or IP enter only a trusted host name or IP, e.g. 127.0.0.1.
     Enter the port separately. Omit the protocol, port and path from
     the host field. The app supplies HTTP and /mcdu/mcdu.html.
  4. Choose Save. The change applies on the next MCDU connection.
     To reconnect while parked, use Pause monitoring followed by Resume
     monitoring. Reopen PERF TAKEOFF and confirm LIVE again.

The host setting changes only the MCDU reader. FSUIPC7 and simulator
monitoring still run locally. Use only a trusted MCDU web interface.


5. AUDIO AND ADDITIONAL VOICE PACKS
============================================================================

The volume slider controls the overall level. The adjacent selector
applies a common boost from 0 to +12 dB. Rotate boost adds another 0 to
+9 dB to Rotate only. If speech sounds harsh, reduce boost first. Test
each call again after changing the output device or voice pack.

The built-in callouts use a synthetic voice generated with OpenAI Sound
and processed for this application. No original audio from Airbus,
Flight Sim Labs or Fenix is included.

Classic Airbus style is built into the EXE, including the updated
100 knots recording. It works without any external WAV files. If you see
only a Classic Airbus style label, no external pack has been detected.
The voice selector appears automatically when a pack is found.

Install a voice pack

  1. Open the folder containing the EXE you actually run. Create Voices
     there if it is missing. Create one subfolder per voice. The name
     of that subfolder becomes the name in the voice selector.

  2. Place the recordings directly inside that subfolder. Use these
     exact file names, including the hyphen in 100-knots.wav.

       FSLA32X-Callouts\
         FSLA32X Callouts.exe
         Voices\
           My Voice\
             100-knots.wav
             V1.wav
             Rotate.wav

     Export each clip as uncompressed PCM WAV, mono, 22,050 Hz, 16-bit.
     Use short, clear recordings of up to 30 seconds each
     with little leading silence. Renaming an MP3 to .wav will not
     convert it. Check for hidden file extensions such as V1.wav.wav.

  3. Start Callouts or right-click its TRAY ICON and choose Refresh voice
     packs. Select My Voice from the list next to Rotate boost. Use the
     Test buttons to check the three calls. Exit normally to remember
     the selection by folder name.

  4. To update a pack, replace its WAV files and refresh again. To remove
     one, move its folder outside Voices and refresh. The built-in voice
     remains available. Selection and refresh are disabled while LOCKED.

Partial packs are supported. To change only the Rotate call, create

       Voices\My Rotate\Rotate.wav

Select My Rotate. The app will use your recording for Rotate and the
built-in recordings for 100 knots and V1. A missing, unreadable, silent
or unsupported clip falls back to Classic for that call. Look for
"Classic fallback" after selecting a pack. A folder needs at least one
recognized file name to appear. Loose WAV files beside the EXE or in the
top level of Voices are ignored. Older 0.wav, 1.wav and 2.wav files map
to 100-knots.wav, V1.wav and Rotate.wav respectively.

Use only recordings you own or have permission to use and share.


6. STATUS GUIDE AND AUTOMATIC RECOVERY
============================================================================

  Checking flight...    Waiting for stable telemetry and a supported view.
  Show PERF TAKEOFF     Select the correct page on the aircraft MCDU.
  No display data       The reader cannot see enough display characters.
  WAIT                  Waiting for complete, consistent speed entries.
  LIVE                  Two consecutive valid readings agree.
  HELD                  The last confirmed values are retained while a
                        different page is shown in the same valid session.
  LOCKED                Speeds are fixed for the roll. The reader is closed.
  Auto / retry in ...   The next connection attempt is scheduled.

There is no 30-minute session limit or 20-minute HELD limit. HELD is a
snapshot. A blank display, incomplete or changed values on PERF TAKEOFF,
a session change or loss of the reader can invalidate the saved speeds.

Before LOCKED, a reader error or five seconds without a response clears
the values. After consecutive failures, retries follow after 35 seconds,
70 seconds, then 120 seconds after each further failure. A fresh LIVE
reading resets this sequence. Attempts require a stable flight on the
ground below 45 kt. An open reader waiting for data is not a failure.

After ESC or Active Pause in an established flight, allow about three
seconds of stable data in cockpit or external view, plus reconnection
time. A new flight, reload or aircraft change requires the full check.
Reconfirm the speeds. A pause during the roll above 60 kt does not
automatically re-arm calls for that roll.

After LOCKED, losing the MCDU alone does not stop the calls. IAS and
valid simulator state are still required. If V1 and VR are equal and
both calls are enabled, they play as a combined call. After a detected
rejected takeoff or liftoff the roll session ends automatically.


7. TROUBLESHOOTING
============================================================================

  The window will not appear.
      Check the hidden tray icons, click the icon once or run Show.cmd.
      If the title shows an older version, exit it before opening this one.

  The app stays in monitoring or cannot find the aircraft.
      Verify the game files in Steam or the Xbox app if SimConnect reports
      an error. Start the game through its usual client. Check FSUIPC7,
      the aircraft variant and the camera.
      Leave menus, pause and Slew. Use cockpit or external view and let
      the simulator clock advance while on the ground below 45 kt.

  SimConnect / check installation or internal DLL missing.
      Start MSFS 2024 from its usual client. For Steam, check that the
      game is in a registered local library. Use the client's file
      verification option. Callouts retries discovery every five seconds
      while FSUIPC7 is supplying data. If a Windows error number appears,
      include it in your report.

  The MCDU is unavailable or the app keeps retrying.
      Check that the FSLabs web interface is available, the host and port
      are correct, WebView2 Runtime is installed and Reader.js is beside
      the EXE. Restore Automatic (this computer) for a local installation.

  Speeds are missing or appear to belong to a previous flight.
      While parked, use Pause monitoring and Resume monitoring from the
      hidden window menu. Display PERF TAKEOFF and check for a new LIVE
      reading. Do not rely on the previous values.

  No sound, duplicate V1 or the wrong voice.
      Select the correct output, check the volume and tick the desired
      calls. Test each one. If the aircraft also calls V1, clear V1 here.
      "Classic fallback" concerns individual pack files. "SAPI fallback
      (no boost)" means Windows speech synthesis is being used instead
      of WAV playback. Check the audio device and restart the app.

  Reporting a problem.
      Include the app version, aircraft variant, displayed status and the
      steps that reproduce the problem. Roll.log is written beside the EXE
      when the folder is writable. Review logs and screenshots for private
      information before sharing them.


8. WINDOWS STARTUP, SETTINGS AND UPDATES
============================================================================

Start minimized sends the app to the tray on launch. Start with Windows
registers the current EXE for the current Windows user at sign-in. These
are separate options. Enable automatic startup only from the permanent
installation. The checkbox changes the Windows startup entry immediately.
It compares the registered path with the current EXE, so another copy can
still be registered even if this copy shows an empty checkbox.

Settings shared by installations under the same Windows account

  %LOCALAPPDATA%\FSLA32X\settings.txt   Audio, calls and window preferences
  %LOCALAPPDATA%\FSLA32X\mcdu.txt       Saved host and port, if configured
  %LOCALAPPDATA%\FSLA32X\Reader\        WebView2 profile

To update, exit the running copy, back up your installation and settings,
and replace the application files as a matched set. Keep your Voices
subfolders and custom recordings. If the EXE path stays the same, the
existing startup entry can continue to use that path.

When upgrading from 1.0.0, move the old SimConnect.dll and any legacy
0.wav, 1.wav, 2.wav, Classic0.wav, Classic1.wav and Classic2.wav beside
the EXE to your backup. Leave the entire Voices folder intact.

Before moving or removing the application, clear Start with Windows in
the registered copy and choose Exit. After a move, enable it again from
the new location if desired. To uninstall, remove the application folder
after backing up any voices you want to keep. Delete the shared settings
folder only if no other copy needs it.


9. DISCLAIMER AND CREDITS
============================================================================

Freeware for personal, non-commercial use. See FREEWARE.md for the
application terms. LICENSE.txt and NOTICE.txt cover third-party software.

FSLA32X Callouts is an independent hobby project for entertainment and
desktop flight simulation. It is not certified aviation equipment. Never
use it to operate a real aircraft, train flight crews or make decisions
that affect safety. The software may miss, delay or repeat a callout, or
display incorrect or outdated information. You are responsible for
checking the simulated aircraft's data and using the software appropriately.

The software is provided "as is" and "as available", without warranties
of any kind, express or implied, including merchantability, fitness for a
particular purpose and non-infringement. To the fullest extent permitted
by applicable law, the authors and contributors disclaim liability for loss
or damage arising from use of the software or inability to use it, including
loss of data and interruption of service. Nothing in this notice excludes
rights or liabilities that applicable law does not allow to be excluded.

Development and documentation were assisted by OpenAI Codex, including
code review, implementation and automated test preparation. The project
owner directed development and tested the application in the simulator.

This project is independent of Airbus, Flight Sim Labs, Microsoft, the
FSUIPC developers and OpenAI. No sponsorship, affiliation or endorsement
is implied. Product names and trademarks belong to their respective owners.
See LICENSE.txt and NOTICE.txt for the accompanying third-party notices.
