# Keyflash: Visual Feedback Utility for Keyboard Backlighting

Keyflash is an open-source Windows utility developed in C#. It is specifically engineered to provide instantaneous, visual feedback on keypress events by dynamically controlling and flashing the backlights on designated Lenovo laptop keyboards.

This program functions as a feedback layer, translating input signals into immediate visual responses to enhance user interaction and provide real-time operational indication.

![Keyflash Screenshot 1](Resources/Screenshot1.png)
![Keyflash Screenshot 2](Resources/Screenshot2.png)

## Core Functionality & Features

The utility is designed to offer a robust and stable feedback mechanism, characterized by the following features:

*   **Keystroke Feedback:** Provides reactive visual feedback by triggering controlled flash effects precisely upon key presses.
*   **Precision Control:** Users can adjust the flash duration, allowing for fine-tuning of the visual signal to match operational preference.
*   **Signal Integrity:** The utility incorporates logic to disregard signals generated while a key is held down, ensuring that the feedback remains crisp and meaningful.
*   **System Integration:** Features support for both automatic startup and silent background operation, ensuring the utility is available when needed without disrupting user workflow.
*   **Resource Efficiency:** Built for lightweight operation, Keyflash is designed to integrate smoothly with existing system processes without significant performance overhead.

## Technical Requirements & Environment Setup

This section outlines the specific environment requirements for both end users and developers to ensure a smooth installation and development experience.

### ➡️ For End Users (Operating Requirements)
To run Keyflash, the following must be present on your system:
*   **Operating System:** Windows (Windows 8.1 or newer).
*   **Hardware:** Compatible Lenovo laptop keyboard with exposed backlighting control interfaces.
*   **Installation Method:** The pre-built executable requires no additional setup beyond copying and running.

### 💻 For Developers (Development Environment)
If you wish to build the application from source code, the following development environment is required:
*   **Runtime Environment:** .NET 8.0 SDK installed on your local machine.
*   **NuGet Package Dependencies:** The project specifically requires and references the `System.Management` NuGet package. This package provides the low-level system access needed to interface with hardware controls for the keyboard backlighting.

## Operational Guide

**How the System Operates:**
Keyflash operates as a dedicated keyboard event monitor. Upon detection of a keypress on a supported LOQ keyboard, the utility intercepts the event. It then processes this signal and triggers a visual pulse on the backlighting array, providing immediate visual feedback to the user regarding the input event.

**Usage Instructions:**
1.  **Initiate:** Launch the `LOQ-KeyFlash.exe` application.
2.  **Configure:** Access the application's interface to enable the desired flash effect and set the flash duration to your desired parameters.
3.  **Operation:** Once configured, the utility functions in the background, providing real-time visual feedback every time a key is pressed.

## Licensing & Attribution

**License:** This project is released under the permissive MIT License.
**Author:** Rifaad Daafir
**GitHub Repository:** https://github.com/Daafir-Rifaad