# Waydesk

Experimental Windows desktop canvas, formerly DeskCanvas. Version 0.6.0.

![Waydesk logo](Waydesk.png)

## Build a standalone Windows application
On Windows with .NET 8 SDK, run `Build-Waydesk.cmd`. The output is `dist/Waydesk.exe`. End users do not need the SDK. Alternatively, upload this source to GitHub, open Actions > Build Waydesk for Windows > Run workflow, and download the artifact after a successful build. Extract it before running. The executable is unsigned and may trigger SmartScreen.

## Workspace
Uses the existing `%LOCALAPPDATA%/DeskCanvasPrototype` directory to retain compatibility. Back it up and close older versions before running. Use the tray to switch modes or restore wallpaper. Existing font choices require local installation.

## Status
Experimental; Windows compilation and runtime have not been verified in the source preparation environment. No installer or signed binary is included. Existing V0.5 limitations remain.
