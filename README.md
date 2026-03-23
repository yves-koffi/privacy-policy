# Dynamic Privacy Policy for Mobile Apps

A lightweight, professional, and dynamic Privacy Policy page designed for **Android (Google Play)** and **iOS (Apple App Store)** compliance.

This repository allows you to host **one single file** that automatically adapts its content (App Name, Platform specific clauses, and Service links) based on the URL structure.

## Live Demo Structure
Once hosted on GitHub Pages, your URL will look like this:
`https://<your-username>.github.io/<repo-name>/<AppName>?platform=<ios|android>`

---

## Features
- **Dynamic App Name**: Extracted automatically from the URL path.
- **Platform Switching**: Displays specific clauses for iOS or Android via query parameters.
- **Service-Based Links**: Toggle links for AdMob or Firebase Analytics dynamically.
- **Modern Design**: Clean, responsive, and mobile-friendly UI.
- **Store Compliant**: Built to satisfy Google Play and Apple App Store review requirements.

---

## 🛠 How to Use

### 1. Setup
1. Edit `index.html` and replace `support@your-domain.com` with your actual support email.
2. Push the code to your GitHub repository.
3. Go to **Settings > Pages** and enable GitHub Pages on the `main` branch.

### 2. URL Configuration
You don't need to create new folders or files for new apps. Simply change the URL you submit to the App Stores:

#### For Android Apps:
`https://your-username.github.io/privacy/My-App-Name?platform=android&ads=true`
- **Result**: Displays "My App Name" and includes Google Play & AdMob links.

#### For iOS Apps:
`https://your-username.github.io/privacy/My-App-Name?platform=ios&analytics=true`
- **Result**: Displays "My App Name", includes iOS tracking transparency clauses, and Firebase links.

---

## Query Parameters Reference

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `platform` | `android` | Shows Android-specific compliance text. |
| `platform` | `ios` | Shows iOS-specific compliance text. |
| `ads` | `true` | Displays the AdMob privacy link. |
| `analytics` | `true` | Displays the Firebase Analytics privacy link. |

---

## Customization
The app name is taken from the last part of the URL path:
- `.../privacy/Fitness-Tracker` → **Fitness Tracker**
- `.../privacy/Daily_Planner` → **Daily Planner**

The script automatically replaces dashes (`-`) and underscores (`_`) with spaces for a clean display.

---

## Legal Disclaimer
This template is a general guide. While it is designed to meet standard App Store requirements, please review the content to ensure it matches your specific data collection practices.

## License
This project is open-source and free to use for your personal or commercial applications.