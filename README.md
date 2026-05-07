# DeskSort

DeskSort is a native macOS utility that automatically organizes Desktop screenshots into categorized folders using OCR-based text recognition and real-time file monitoring. The application integrates directly with macOS system APIs to detect new screenshots, analyze their contents, and maintain a clean, structured Desktop experience.

## Features

- Automatically detects new screenshots on the Desktop
- Organizes screenshots into categorized folders
- OCR-based text extraction using Apple Vision Framework
- Real-time Desktop monitoring
- Native macOS integration
- Clean and lightweight background utility
- Optional menu bar controls and activity panel
- Uses macOS Desktop stacks for a seamless visual experience

## Tech Stack

### Core Technologies
- Swift
- SwiftUI

### macOS Frameworks
- FileManager
- DispatchSource
- Vision Framework
- UserNotifications
- MenuBarExtra

### Development Tools
- Xcode
- macOS Sonoma

## Demo / Screenshots

### Desktop Auto-Organization
![Desktop Preview](./screenshots/desktop-preview.png)

### Menu Bar Utility
![Menu Bar](./screenshots/menu-bar.png)

### OCR Classification
![OCR Demo](./screenshots/ocr-demo.png)

## Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/desksort.git
