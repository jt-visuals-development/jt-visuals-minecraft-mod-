# jt-visuals+

A client-side visuals mod for Minecraft Java Edition **1.21.11** on Fabric. It gives the title screen a blue-hour valley landscape and brings the settings menu into the world. Press **Right Shift** to place a floating glass panel in front of you. You can walk around it, look back, and point the controller ray at a setting.

You can install the prebuilt JAR or [build your own installable JAR from the source code in this repository](#build-the-mod-jar-from-the-source-code).

## Installation

1. Create or select a Fabric instance for Minecraft **1.21.11** with Java **21 or newer**.
2. Put `jt-visuals-plus-0.1.0.jar` and **Fabric API for 1.21.11** in that instance’s `mods` folder. The mod requires Fabric Loader **0.18.4 or newer** and Fabric API **0.141.3 or newer**.
3. Launch Minecraft and join a world. Press **Right Shift** to open the ClickGUI.

**Mod Menu** is optional. With a compatible 17.x version installed, the title screen gains a **Mods** button that opens Mod Menu’s own screen. Install jt-visuals+ on the client only.

## Visual modules

| Module | What it does |
| --- | --- |
| Orbit Orbs | Glowing orbs circle your shoulders and trail behind when you sprint. Adjust their count, color, size, glow, and trail length. |
| Ambient Particles | Warm fireflies drift near the ground. Adjust density and brightness. |
| Jump Circles | A glowing ring with the jt+ mark expands from your takeoff point. Use the theme accent or a custom color, and adjust size, glow, and fade duration. |
| Crosshair | Choose Dot, Plus, Ring + Dot, Split Cross, or Corner Brackets. Adjust color, size, and outline. Disable the module to restore the vanilla crosshair. |
| Weather Changer | Preview Clear, Rain, or Thunder locally. The server retains control of gameplay weather. |

Orbit Orbs starts enabled. The other four modules start disabled.

## Controls

| Input | Action |
| --- | --- |
| Right Shift | Place the panel at your current location, or close it. Reopening places it in front of you again. |
| Aim + left-click | Activate the highlighted control or toggle a module. |
| Aim + right-click | Open settings for the targeted module or Menu Sound. The adjacent settings button does the same thing. |
| Tab / Enter | Move keyboard focus / activate the focused control. |
| Escape | Back out of contextual settings, then close the panel. |

While the panel is open, the controller ray replaces the HUD crosshair for aiming. Clicks away from the panel pass through to normal gameplay.

## Appearance and sound

Open **GUI** for Glass, Rose Glass, Smoked Glass, or custom glass and accent colors, opacity, and frost. The accent carries through to the controller, ray, and hit ring.

Open **Preferences** for Reduced Motion and Menu Sound. Sound starts muted. Its settings include volume, separate Hover, Select, Open, and Close cues, and a Preview button for auditioning a cue even while muted. Preferences are saved per instance in `config/jt-visuals-plus.json`.

## Build the mod JAR from the source code

1. On GitHub, choose **Code → Download ZIP** and extract the archive. You can also clone the repository or extract the shared source ZIP.
2. Install **JDK 25** and point `JAVA_HOME` at its installation directory. The build uses JDK 25 and produces a mod compatible with Java 21.
3. Open a terminal in the extracted folder that contains **both** `build.gradle` and `gradlew.bat`. If you only see another folder, open that folder first.
4. Run the command for your platform. The included Gradle wrapper downloads Gradle and the Minecraft and Fabric dependencies on the first build, so keep your internet connection on.

   **Windows PowerShell**

   ```powershell
   .\gradlew.bat build
   ```

   **Linux or macOS**

   ```sh
   chmod +x gradlew
   ./gradlew build
   ```

5. Wait for **BUILD SUCCESSFUL**, then open `build/libs/` inside the project. For version 0.1.0, copy **`jt-visuals-plus-0.1.0.jar`** into your Fabric instance’s `mods/` folder alongside Fabric API. The separate `-sources.jar` contains source code for developers.
6. Launch your Minecraft 1.21.11 Fabric instance to play with the JAR you built.

To test directly from the source tree, run `.\gradlew.bat runClient` on Windows or `./gradlew runClient` on Linux or macOS. The development client uses the project-local `run/` folder.
