<h1 align="center">
  LetMeReShade
</h1>
<p align="center">
  <img src="https://github.com/itsOwen/LetMeReShade/blob/main/assets/shade.jpg" alt="Centered Image" width="800"/>
</p>
<p align="center">
  <i>LetMeReShade is a tool that allows users to apply custom shaders and visual effects to their favorite games, enhancing graphics and providing a unique visual experience tailored to individual preferences. This is a Ultimate Steam Deck graphics enhancement suite with advanced shader customization and Vulkan support via VkBasalt!</i>
</p>

## Table of Contents
- [Installation](#installation)
  - [Decky Store Installation](#decky-store-installation)
  - [Manual Installation](#manual-installation)
- [Plugin Overview](#plugin-overview)
- [Installing ReShade & VkBasalt](#installing-reshade--vkbasalt)
  - [Video Overview + Usage](#video-overview)
  - [ReShade Installation Options](#reshade-installation-options)
  - [VkBasalt Installation](#vkbasalt-installation)
- [Applying Shaders to Games](#applying-shaders-to-games)
  - [Steam Games](#steam-games)
  - [Heroic Games](#heroic-games)
  - [API/DLL Selection Guide](#apidll-selection-guide)
- [Using ReShade In-Game](#using-reshade-in-game)
- [Custom Shaders](#custom-shaders)
  - [Directory Structure](#directory-structure)
  - [Installing Custom Shaders](#installing-custom-shaders)
  - [Creating Presets](#creating-presets)
- [Manual Patching](#manual-patching)
- [Configuration Files](#configuration-files)
- [Troubleshooting](#troubleshooting)
  - [Common Issues](#common-issues)
  - [Linux Games vs Windows Games](#linux-games-vs-windows-games)
  - [Game-Specific Solutions](#game-specific-solutions)
- [FAQ](#faq)

## Installation

### Decky Store Installation

1. Make sure you have [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) installed on your Steam Deck
2. Open the Quick Access menu (the "..." button)
3. Select the Decky icon (the plug icon)
4. Go to the Store tab
5. Search for "LetMeReShade" and click Install
6. Enjoy.

### Manual Installation

1. Download the latest release from [GitHub Releases](https://github.com/itsOwen/LetMeReShade/releases)
2. Download Decky Loader Plugin.
3. Enable Developer mode in decky settings.
4. Browse the file manager and select the zip.
5. Wait for the process to complete.

## Plugin Overview

LetMeReShade provides an easy way to install and manage two different graphics enhancement tools:

- **ReShade**: For DirectX and OpenGL games (most Windows games via Proton)
- **VkBasalt**: For Vulkan-based games

These tools allow you to apply post-processing effects to your games, including:
- Sharpening for improved clarity
- Color correction and enhancement
- Anti-aliasing improvements
- Depth-based effects
- Ambient occlusion, screen-space reflections, and more

## Video Overview

[![Video Title](https://img.youtube.com/vi/RvPkeBeSgoQ/0.jpg)](https://www.youtube.com/watch?v=RvPkeBeSgoQ&t=10s)

## Installing ReShade & VkBasalt

After installing the plugin, open the Quick Access menu and select the LetMeReShade plugin from the list.

### ReShade Installation Options

The plugin offers several ReShade installation options:

- **ReShade Latest**: The most recent version (recommended for most users)
- **ReShade Last Version**: An older stable version (if latest has compatibility issues)
- **Addon Support**: Toggle for enabling addon support (optional, not recommended for online games)

To install ReShade:
1. Select your preferred version from the dropdown
2. Toggle "Enable Addon Support" if needed (not recommended for online multiplayer games)
3. Click "Install ReShade"

> **Note on Addon Support**: While addons offer more functionality, they may trigger anti-cheat systems in online games. It's recommended to use the non-addon version for multiplayer games.

### VkBasalt Installation

For Vulkan games, you'll need VkBasalt instead of ReShade:

1. In the VkBasalt Management section, click "Install VkBasalt"
2. Wait for the installation to complete

Both ReShade and VkBasalt can be installed simultaneously, as they target different graphics APIs.

## Applying Shaders to Games

### Steam Games

1. In the Steam Games section, select your game from the dropdown
2. Choose an API/DLL override (or select "Automatic" to let the plugin detect the best option)
3. Click "Install ReShade" for DirectX/OpenGL games or "Enable VkBasalt" for Vulkan games
4. The plugin will automatically set the correct launch options for your game

> **Important**: If the plugin detects that your game is a Linux native version, it will warn you. ReShade only works with Windows games running through Proton. You'll need to force Proton compatibility mode in the game's properties and reinstall the game to get the Windows version.

### Heroic Games

For games from Epic Games Store, GOG, or Amazon Games installed through Heroic Games Launcher:

1. In the Heroic Games ReShade section, select your game from the dropdown
2. Choose a DLL override or use "Automatic"
3. Click "Install ReShade"
4. The plugin will install ReShade and update the Heroic configuration automatically

### API/DLL Selection Guide

When selecting an API/DLL override, consider:

- **Automatic**: Recommended for most users - detects the appropriate API
- **DXGI**: For modern DirectX 10/11/12 games
- **D3D9**: For older DirectX 9 games
- **D3D11**: Specific DirectX 11 implementation
- **OpenGL32**: For OpenGL-based games
- **Other options**: For specific cases where the common options don't work

## Using ReShade In-Game

Once installed, here's how to use ReShade in your games:

1. Launch your game
2. Press the **HOME** key on your keyboard (or map a controller button to HOME)
3. The ReShade overlay will appear, showing available effects
4. Use the menu to enable/disable effects and adjust settings
5. Create and save presets for different games or scenarios
6. Toggle effects on/off with the specified hotkeys

For VkBasalt, effects are toggled with the HOME key but there's no interactive menu - you'll need to configure effects beforehand.

## Custom Shaders

### Directory Structure

ReShade shaders are stored in specific locations:

- **ReShade Shaders**: `~/.local/share/reshade/ReShade_shaders/`
  - Standard repositories: `reshade-shaders`, `sweetfx-shaders`, etc.
  - Merged shaders (when enabled): `Merged/Shaders` and `Merged/Textures`
- **External Shaders**: `~/.local/share/reshade/External_shaders/`
- **VkBasalt Shaders**: `~/.config/reshade/Shaders/` and `~/.config/reshade/Textures/`

### Installing Custom Shaders

To add your own custom shaders:

1. **For ReShade**:
   - Place `.fx` shader files in `~/.local/share/reshade/External_shaders/`
   - They will automatically be linked to the Merged shaders directory

2. **For VkBasalt**:
   - Place `.fx` files in `~/.config/reshade/Shaders/`
   - Place textures in `~/.config/reshade/Textures/`
   - Edit `~/.config/vkBasalt/vkBasalt.conf` to include your shader names

### Creating Presets

ReShade allows you to save and load presets:

1. Configure your effects in-game using the ReShade overlay
2. Click "Save" in the Home tab of the ReShade interface
3. Name your preset (it will be saved as an `.ini` file in the game directory)
4. Load presets from the Home tab when you want to switch configurations

## Manual Patching

For games that don't work with automatic patching, you can use manual patching:

1. In the LetMeReShade plugin interface, go to the Manual Patching section
2. Select the game you want to patch
3. Choose the appropriate DLL to override
4. Click "Apply Patch" and confirm

Example for Stardew Valley (as mentioned in the README):

1. First, ensure you're using the Windows version of the game:
   - Uninstall Stardew Valley
   - Go to Stardew Valley's properties/compatibility and check "Force Compatibility" 
   - Select Proton Experimental
   - Reinstall the game (now it will be the Windows version)
2. Open LetMeReShade, and use the Manual Patching section
3. Select Stardew Valley, select OpenGL for the DLL, and click Apply Patch
4. Download Fadedew preset and place it in the Stardew Valley folder

## Configuration Files

Important configuration files:

- **ReShade.ini**: Located at `~/.local/share/reshade/ReShade.ini`
  - Controls global ReShade settings
  - Defines effect and texture search paths
  - Sets key bindings and performance options

- **vkBasalt.conf**: Located at `~/.config/vkBasalt/vkBasalt.conf`
  - Controls which effects are enabled for VkBasalt
  - Configures effect parameters
  - Sets keybindings and paths

Example vkBasalt.conf:
```conf
effects = cas:clarity
reshadeTexturePath = "/home/deck/.config/reshade/Textures"
reshadeIncludePath = "/home/deck/.config/reshade/Shaders"
clarity = /home/deck/.config/reshade/Shaders/Clarity.fx
depthCapture = off
toggleKey = Home
enableOnLaunch = False
casSharpness = 0.4
```

## Troubleshooting

### Common Issues

**Overlay Not Appearing**
- Verify the correct DLL override is selected
- Ensure HOME key is properly mapped
- Check if the game supports the selected enhancement engine
- Check if the Reshade files are in the right directory (Due to a lot of exe in games it could place the files in wrong directory) So you can manually copy paste those files where the game exe is.
- For Vulkan games, remember VkBasalt doesn't have a menu like ReShade

**Game Crashes on Launch**
- Try a different DLL override
- Disable any third-party overlays (Steam overlay, Discord, etc.)
- Check for compatibility with the game
- Make sure you're using the Windows version of the game through Proton
- Some Games like Crysis 2 Maximum Edition will give error on launch try removing the launch options

**Performance Issues**
- Disable resource-intensive shaders
- Reduce shader quality settings
- Try a different ReShade version
- For weak hardware, stick to lighter effects like CAS (sharpening)

### Linux Games vs Windows Games

ReShade only works with Windows games running through Proton, not native Linux games. If the plugin detects your game is a Linux version, you'll need to:

1. Right-click the game in Steam
2. Go to Properties → Compatibility
3. Check "Force the use of a specific Steam Play compatibility tool"
4. Select "Proton Experimental" or the latest Proton version
5. Reinstall the game to download the Windows version

### Game-Specific Solutions

**Stardew Valley**
- Make sure to use the Windows version via Proton
- Use OpenGL DLL override instead of DirectX
- Install the Fadedew preset for best results

**Unity Engine Games**
- Usually work best with DXGI or D3D11
- If you experience crashes, try D3D9 instead

**Unreal Engine Games**
- Typically use D3D11 for UE4 games
- Newer UE5 games may require DXGI

## FAQ

**Q: Does this work with all games?**  
A: Most Windows games running through Proton should work with either ReShade or VkBasalt, but compatibility can vary. Native Linux games won't work with ReShade.

**Q: Will this get me banned in online games?**  
A: Using ReShade without addon support is generally safe for most games, but some strict anti-cheat systems may still detect it. Use at your own risk in competitive online games. VkBasalt is less likely to trigger anti-cheat.

**Q: How do I uninstall everything?**  
A: Use the "Uninstall ReShade" and "Uninstall VkBasalt" buttons in the plugin interface. This will remove all components.

**Q: Why does my game show the "Linux game detected" warning?**  
A: Some games on Steam offer both Linux and Windows versions. ReShade only works with the Windows version running through Proton. Follow the instructions to force Proton compatibility.

**Q: Can I use ReShade and VkBasalt together?**  
A: No, you should use ReShade for DirectX/OpenGL games and VkBasalt for Vulkan games. Using both on the same game will likely cause conflicts.

**Q: Where can I find more shaders?**  
A: You can find additional shaders from:
- [[ReShade Forum](https://reshade.me/forum/shader-presentation)](https://reshade.me/forum/shader-presentation)
- [[GitHub repositories](https://github.com/topics/reshade-shaders)](https://github.com/topics/reshade-shaders)
- [[Nexus Mods](https://www.nexusmods.com/)](https://www.nexusmods.com/) (search for ReShade presets)

**Q: How do I backup my configurations?**  
A: To backup your configurations, save these directories:
- `~/.local/share/reshade/` for ReShade
- `~/.config/vkBasalt/` and `~/.config/reshade/` for VkBasalt

---

<p align="center">Made with ❤️ for the Steam Deck Community</p>