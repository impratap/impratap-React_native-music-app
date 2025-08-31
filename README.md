# Music Player App

A cross-platform music player application built with React Native, allowing users to play and manage audio tracks seamlessly on Android and iOS devices.

## Features

- Play, pause, and skip audio tracks.
- Slider for track progress control.
- Safe area handling for modern device compatibility.
- Customizable UI with vector icons.
- Background audio playback support.

## Tech Stack

- **Framework**: React Native (`0.81.0`)
- **Libraries**:
  - `react-native-track-player` (`^4.1.2`): Audio playback functionality.
  - `@react-native-community/slider` (`^5.0.1`): Track progress slider.
  - `react-native-vector-icons` (`^10.3.0`): Icon support for UI.
  - `react-native-safe-area-context` (`^5.5.2`): Safe area layout handling.
- **Development Tools**:
  - TypeScript (`^5.8.3`) for type-safe code.
  - Jest (`^29.6.3`) for testing.
  - ESLint (`^8.19.0`) and Prettier (`^2.8.8`) for code linting and formatting.
  - Babel (`^7.25.2`) for JavaScript transpilation.
- **Node Version**: >=18

## Prerequisites

- Node.js (>=18)
- React Native development environment set up (see [React Native CLI Setup](https://reactnative.dev/docs/environment-setup))
- Android SDK (for Android development)
- Xcode (for iOS development)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd music_player
