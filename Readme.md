# VirtualSpace

> A Virtual Desktop Enhancement GUI Program For Win10 & Win11

[![License](https://img.shields.io/github/license/newlooper/VirtualSpace "License")](https://github.com/newlooper/VirtualSpace/blob/main/COPYING)
[![Download Lastest](https://img.shields.io/github/v/release/newlooper/VirtualSpace "Download Lastest")](https://github.com/newlooper/VirtualSpace/releases)
[![Total Downloads](https://img.shields.io/github/downloads/newlooper/VirtualSpace/total "Total Downloads")](https://github.com/newlooper/VirtualSpace/releases)

## 1. Intro

### 1.1 Design memo

cn: https://newlooper.com/post/original/cs/os/windows/virtualdesktop/

## 2. Download & Installation

### 2.1 install from MS-Store 👍👍👍

[<img width="200" height="75" alt="microsoft-btn" src="https://github.com/user-attachments/assets/73a868f5-495a-42f1-bc03-26ec41cc0900" />](https://apps.microsoft.com/detail/9MWZP95SLT95) 

### 2.2 install use Winget 👍👍

```powershell
winget install NewLooper.VirtualSpace
```

### 2.3 install use .MSI 👍

download from [Releases](https://github.com/newlooper/VirtualSpace/releases) page.

~~VirtualSpace is green software, All used files are in its own directory, just unzip to a local dir (eg. `your desktop`\VirtualSpace) and run.~~

> [!IMPORTANT]
>
> Due to security concerns related to [Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/), and to simplify subsequent software updates and deployments, VirtualSpace, starting with version 1.0, is no longer released as portable software, but instead is packaged as an MSI installer.

### 2.4 build the program yourself (see below).

## 3. Build

> Suggested Target Platform `x64`

### 3.1 main program

- build VirtualSpace

> Note
> 
> WinForms\AppController is currently not used by VirtualSpace, you may unload it in your IDE

### 3.2 plugins

- Cube3D —— plugin for virtual desktop switch effects
  - ~~build Cube3D project~~
  - ~~put `all generated files` into main program's plugins Folder eg: `plugins\Cube3D`~~
  - ~~Run Cube3D.exe after VirtualSpace started~~
  - built-in since VirtualSpace v1.1

## 4. HowTo

### 4.1 Default Hotkey

- LWin+Tab  ——  rise main view
- Ctrl+Alt+F12  ——  config panel
- LWin+LCtrl+<↑ ↓ ← →>  ——  switch virtual desktop

## 5. Q&A

- Q1: Why hotkey not working sometimes.
- A1: This is usually due to Windows UIPI (UAC).
- S1: Run VirtualSpace as Administrator to fix this.

[Others](https://github.com/newlooper/VirtualSpace/issues?q=is%3Aissue)

## 6. Demos

### Video

[![](https://res.cloudinary.com/marcomontalbano/image/upload/v1662744032/video_to_markdown/images/youtube--aFUo2kLYUy0-c05b58ac6eb4c4700831b2b3070cd403.jpg)](https://www.youtube.com/watch?v=aFUo2kLYUy0 "")

### Image

![05](https://github.com/newlooper/images/blob/main/VirtualSpace/05-SwitchVirtualDesktopInDirecti.gif?raw=true '05')

## Code Signing Policy

Free code signing provided by SignPath.io,
certificate by SignPath Foundation.

### Team

- Committers and reviewers: [Dylan Cheng](https://github.com/newlooper)
- Approvers: [Dylan Cheng](https://github.com/newlooper)

### Privacy Policy

This program will not transfer any information to other
networked systems unless specifically requested by the user
or the person installing or operating it.