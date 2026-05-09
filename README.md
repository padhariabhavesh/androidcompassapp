# Digital Compass App

A modern, premium Digital Compass application built with Flutter. This app utilizes device hardware sensors to provide accurate real-time directional heading, featuring a stunning dark mode UI with custom-painted components and smooth animations.

## Features

* **Real-time Heading:** Accurate directional tracking using device magnetometer sensors.
* **Premium Dark UI:** Beautiful radial gradient background with glowing text and elements.
* **Custom Painted Compass:**
  * Rotating dial with major/minor tick marks and cardinal direction labels (N, E, S, W).
  * Fixed 3D-styled magnetic needle with realistic shading and drop shadow.
* **Smooth Animations:** Fluid dial rotation preventing snapping at the 360/0 degree boundary.
* **Direction String:** Displays current cardinal and ordinal directions (e.g., N, NE, E, SE).
* **Sensor Fallback:** Graceful error handling for devices lacking necessary hardware sensors.

## Technologies Used

* **Framework:** [Flutter](https://flutter.dev/) (SDK ^3.11.4)
* **Language:** Dart
* **Hardware Integration:** [`flutter_compass`](https://pub.dev/packages/flutter_compass) plugin for sensor data.
* **Custom UI:** `CustomPainter`, `AnimatedRotation`, and `StreamBuilder` for reactive UI updates.

## Getting Started

### Prerequisites

* Flutter SDK installed on your machine.
* An Android or iOS device/emulator with magnetometer sensors (Note: Emulators may not support hardware compass sensors properly, physical device is recommended for testing).

### Installation

1. Clone the repository or download the source code.
2. Navigate to the project directory:
   ```bash
   cd androidcompassapp
   ```
3. Install dependencies:
   ```bash
   flutter pub get
   ```
4. Run the application:
   ```bash
   flutter run
   ```

## Project Structure

* `lib/main.dart`: Contains the entire application logic, including the `CompassScreen` and custom painter classes (`CompassDialPainter`, `CompassNeedlePainter`).
* `pubspec.yaml`: Project metadata, SDK constraints, and dependencies.

## Design Details

The UI is designed to feel native and high-quality, utilizing specific color palettes:
* Background: Deep Slate gradients (`0xFF1E293B` to `0xFF020617`).
* Accents: Sky Blue (`0xFF38BDF8`) for glow effects and primary text.
* Needle: Vibrant Red (`0xFFEF4444`) for North, Slate (`0xFF94A3B8`) for South with depth shading.