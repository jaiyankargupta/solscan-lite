# SolScan Lite 🚀

A lightweight, high-performance Solana Wallet Explorer built with **React Native** and **Expo**. Explore any Solana wallet address, view SOL balance, track SPL tokens, and monitor recent transactions in real-time.

![SolScan Lite Demo](SolScan/assets/demo.png)

## ✨ Features

- **Wallet Search:** Instantly lookup any Solana wallet address.
- **SOL Balance:** Real-time SOL balance tracking.
- **Token Gallery:** View all SPL tokens held in the wallet with their balances.
- **Transaction History:** Monitor the last 10 transactions with success/failure status.
- **Deep Linking:** Open any transaction directly on Solscan.io for detailed inspection.
- **Demo Mode:** Quick one-click demo using a sample wallet address.
- **Modern UI:** Sleek, dark-themed interface optimized for mobile.

## 🛠️ Tech Stack

- **Framework:** [React Native](https://reactnative.dev/) with [Expo](https://expo.dev/)
- **Language:** TypeScript
- **Network:** Solana JSON-RPC API (Mainnet-Beta)
- **Styling:** Native StyleSheet with a premium dark-mode aesthetic.

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [Expo Go](https://expo.dev/expo-go) app on your mobile device (to test on physical hardware)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/jaiyankargupta/solscan-lite.git
   cd solscan-lite/SolScan
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npx expo start
   ```

4. Scan the QR code with your terminal using the Expo Go app (Android) or Camera app (iOS).

## 📂 Project Structure

```text
SolScan/
├── assets/          # Static assets (images, icons)
├── App.tsx          # Main application logic and UI
├── app.json         # Expo configuration
├── package.json     # Project dependencies
└── tsconfig.json    # TypeScript configuration
```

## 📜 License

This project is open-source and available under the MIT License.
