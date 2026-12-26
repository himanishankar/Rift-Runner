# ElementalAdventure

<div align="center">

# Rift Runner
**An Elemental Adventure powered by Java, libGDX & Gesture Controls**

![Java](https://img.shields.io/badge/Java-94.3%25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-5.7%25-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-Build-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Desktop%20%7C%20Web-4B5563?style=for-the-badge)

</div>

---

## About the Project

**Rift Runner** (*ElementalAdventure*) is a cross-platform game project built with a modular Java core, desktop and browser targets (`lwjgl3` & `teavm`), and an integrated Python-based `gesture` module.

> *[Add a 1–2 sentence description of the gameplay loop or objective here—e.g., dodging obstacles, triggering elemental powers, or using hand gestures to control your runner.]*

---

## Tech Stack & Project Structure

The repository is organized as a multi-module Gradle project:

| Module / Folder | Purpose |
| :--- | :--- |
| **`core/`** | Main game logic, physics, rendering, and shared code |
| **`lwjgl3/`** | Desktop launcher and LWJGL 3 backend |
| **`teavm/`** | Web build target for running the game in the browser |
| **`gesture/`** | Python module for gesture recognition / input handling |
| **`assets/`** | Sprites, audio, fonts, and other game resources |

---

## Getting Started

### Prerequisites
- **Java Development Kit (JDK)** (version configured in `build.gradle`)
- **Python 3** (if running the `gesture/` module)
- **Git**

### 1. Clone the Repository
```bash
git clone [https://github.com/himanishankar/Rift-Runner.git](https://github.com/himanishankar/Rift-Runner.git)
cd Rift-Runner
