# বাংলা ক্যালেন্ডার (Bangla Calendar)

<p align="center">
  <img src="assets/Flag_of_Bangladesh.ico" alt="Bangla Calendar" width="128" height="128">
</p>

<p align="center">
  <strong>A beautiful Bangla date widget for Windows</strong>
</p>

<p align="center">
  <a href="https://github.com/abusayed0206/bangla-calendar/releases/latest">
    <img src="https://img.shields.io/github/v/release/abusayed0206/bangla-calendar?style=flat-square" alt="Latest Release">
  </a>
  <a href="https://github.com/abusayed0206/bangla-calendar/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/abusayed0206/bangla-calendar/ci.yml?style=flat-square&label=CI" alt="CI Status">
  </a>
  <a href="https://apps.microsoft.com/store/detail/9pcmxnfhvb6f">
    <img src="https://img.shields.io/badge/Microsoft%20Store-9pcmxnfhvb6f-blue?style=flat-square&logo=microsoft" alt="Microsoft Store">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/abusayed0206/bangla-calendar?style=flat-square" alt="License">
  </a>
</p>

---

## ✨ Features

- 📅 **বাংলা তারিখ** - Display current Bangla date (দিন, মাস, বছর)
- 🗓️ **পুঞ্জিকা** - Full Bangla calendar view
- 🌸 **ঋতু** - Show current Bangla season (গ্রীষ্ম, বর্ষা, শরৎ, হেমন্ত, শীত, বসন্ত)
- 🖥️ **Desktop Widget** - Always visible on your desktop
- 📌 **System Tray** - Minimize to system tray
- 🚀 **Autostart** - Option to start with Windows
- 🎨 **Beautiful UI** - Bangladesh flag green theme (#006A4E)

## 📥 Installation

### Option 1: Microsoft Store (Recommended)
<a href="https://apps.microsoft.com/store/detail/9pcmxnfhvb6f">
  <img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft Store" width="200">
</a>

Or with winget:

```powershell
winget install 9PCMXNFHVB6F --source msstore
```

### Option 2: Portable Version
1. Download the latest `.zip` from [Releases](https://github.com/abusayed0206/bangla-calendar/releases/latest)
2. Extract and run `bangla-calendar.exe`
3. No installation required!

### Option 3: Build from Source
```bash
git clone https://github.com/abusayed0206/bangla-calendar.git
cd bangla-calendar
cargo build --release
```

## 📸 Screenshots

![explorer_KaJ4jK4uAe](https://github.com/user-attachments/assets/56b889c4-8874-445c-a81f-92f22e77ad0e)



## 🛠️ Tech Stack

- **Language:** Rust (2024 edition)
- **UI Framework:** Native Win32 API via [windows-rs](https://github.com/microsoft/windows-rs)
- **Packaging:** MSIX for Windows Store

## 🔧 System Requirements

- Windows 10 version 1809 (Build 17763) or later
- Windows 11 supported
- x64 architecture

## 📋 Roadmap

- [ ] Theme customization
- [ ] Multiple widget sizes
- [ ] Important Bangla dates/holidays
- [ ] Date converter (Gregorian ↔ Bangla)
- [ ] Notifications for special dates

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) for details.


---

<p align="center">
  Made with ❤️ in Bangladesh 🇧🇩
</p>
