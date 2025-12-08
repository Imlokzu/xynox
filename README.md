<div align="center">

# 🎮 XYNOX

**The Ultimate All-in-One Minecraft Bedrock Launcher**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)](https://github.com/Imlokzu/xynox)
[![Discord](https://img.shields.io/discord/YOUR_DISCORD_ID?color=7289da&label=Discord&logo=discord&logoColor=white)](https://discord.gg/eQv8jvEJ)

*Manage mods, texture packs, servers, and DLL injection in one beautiful interface*

[Download](https://github.com/Imlokzu/xynox/releases) • [Website](https://imlokzu.github.io/xynox/) • [Discord](https://discord.gg/eQv8jvEJ)

</div>

---

## ✨ Features

### 🎯 DLL Injection
- Safe and reliable DLL injection for Minecraft Bedrock
- Inject custom mods with proven method
- Support for popular clients (Horion, Solstice, Onix)
- **Xynox Client coming soon** - Custom client in development

### 🎨 Texture Pack Manager
- Browse and install texture packs with one click
- Automatic updates and easy management
- Pack Porter for Java → Bedrock conversion

### 🌐 Server Browser
- Discover and connect to featured servers
- Real-time player counts and status
- Quick connect functionality

### 🔧 Mod Library
- Access verified mods and clients
- Popular options: Solstice, Horion, Onix
- Safe downloads from trusted sources

### 💎 Beautiful UI
- Clean, modern interface
- Black and white Xynox design
- Smooth animations and transitions

---

## 🚀 Quick Start

### Option 1: Desktop App (Recommended)
1. Download the latest release from [Releases](https://github.com/Imlokzu/xynox/releases)
2. Extract and run `Xynox Launcher.exe`
3. Start Minecraft Bedrock Edition
4. Use the launcher to inject mods or manage packs

### Option 2: Web Version
1. Clone this repository
2. Run `START-INJECTOR-SERVICE.bat` (for DLL injection)
3. Open `bedrock-launcher/website-only/index.html` in your browser
4. Enjoy texture packs and server browser (no injection in web version)

### Option 3: Development Build
```bash
# Install dependencies
cd bedrock-launcher
npm install

# Start Electron app
npm start

# Or build for production
npm run build
```

---

## 📁 Project Structure

```
xynox/
├── bedrock-launcher/          # Main launcher application
│   ├── landing/              # Landing page website
│   ├── website-only/         # Web-only version (no Electron)
│   ├── src/                  # Electron app source
│   └── admin-panel/          # Admin tools for managing content
│
├── launcher/
│   ├── injector/             # DLL injection service
│   │   └── LatiteInjector-master/
│   └── pack-porter/          # Java/Bedrock pack converter
│
├── Solstice-Source-main/     # Xynox Client source (C++)
├── flarial-source/           # Alternative client option
├── clients/                  # Additional client sources
├── scripts/                  # Lua scripts for clients
├── tools/                    # Utilities and helpers
└── archive/                  # Built DLLs and archives
```

---

## 🛠️ Building from Source

### Prerequisites
- **Node.js** 16+ (for launcher)
- **Java JDK 17+** (for Pack Porter)
- **Visual Studio 2022** (for C++ clients)
- **.NET 8.0 SDK** (for injector service)
- **CMake** (for client building)
- **Python 3.8+** (for scripts)

### Build Xynox Client (C++)
```bash
# Build Solstice/Xynox client
BUILD-SOLSTICE.bat

# Or build everything
BUILD-XYNOX.bat
```

### Build Injector Service
```bash
cd launcher/injector/LatiteInjector-master
BUILD-SERVICE.bat
```

### Build Launcher
```bash
cd bedrock-launcher
npm install
npm run build
```

---

## 🎮 Xynox Client (Coming Soon)

A custom DLL client is currently in development.

### Planned Features
- **50+ Modules** across 5 categories
- **Combat**: KillAura, Velocity, Reach, Criticals
- **Movement**: Fly, Speed, NoFall, Spider
- **Visual**: ESP, Xray, Fullbright, Tracers
- **Player**: Freecam, NoClip, AutoSprint
- **Misc**: ClickGUI, HUD Editor, Configs

### Tech Stack
- C++20 with modern features
- DirectX 11/12 rendering
- ImGui for interface
- Lua scripting support
- CMake build system

**Status**: In active development. Use existing clients (Horion, Solstice, Onix) in the meantime.

---

## 📖 Documentation

Visit our website for full documentation:
- **[Official Website](https://imlokzu.github.io/xynox/)** - Complete guides and tutorials
- **[Getting Started](https://imlokzu.github.io/xynox/docs.html)** - Quick start guide
- **[Client Info](https://imlokzu.github.io/xynox/client.html)** - About Xynox Client (coming soon)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## ⚠️ Disclaimer

This project is for educational purposes only. Use at your own risk. The developers are not responsible for any bans or issues that may occur from using this software.

- Always use on private servers or single-player
- Respect server rules and terms of service
- Download only from official sources
- Keep your game and mods updated

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🌟 Credits

- **Solstice Client** - Base for Xynox Client
- **Latite Injector** - Injection framework
- **ImGui** - UI framework
- **Electron** - Desktop app framework
- All contributors and community members

---

## 💬 Community

- **Discord**: [Join our server](https://discord.gg/eQv8jvEJ)
- **GitHub**: [Report issues](https://github.com/Imlokzu/xynox/issues)
- **Website**: [Visit landing page](bedrock-launcher/landing/index.html)

---

<div align="center">

**Made with ❤️ by the Xynox team**

*Open source • Free forever • Community driven*

[⬆ Back to top](#-xynox)

</div>
