# Dynamic Privacy Policy for Mobile Apps (GitHub Pages)

A lightweight, professional, and dynamic Privacy Policy page designed for **Android (Google Play)** and **iOS (Apple App Store)** compliance.

This repository allows you to host **one single file** that automatically adapts its content (App Name and Platform) based on the URL parameters.

---

## 🚀 How to use your URLs

Since this is a dynamic page, you must use the following URL format when submitting to the App Stores.

**Replace `<your-username>` with your GitHub username.**

### 1. For Android (Google Play)
Use the `app` and `platform=android` parameters:
`https://<your-username>.github.io/privacy/?app=My-Awesome-App&platform=android`

### 2. For iOS (App Store)
Use the `app` and `platform=ios` parameters:
`https://<your-username>.github.io/privacy/?app=My-Awesome-App&platform=ios&ads=true&analytics=true`

---

## 🛠 Setup Instructions

1. **Create the Repository**: Name it `privacy`.
2. **Add index.html**: Copy the code provided into a file named `index.html`.
3. **Customize your Email**: Open `index.html` and replace `support@your-domain.com` with your real support email.
4. **Enable GitHub Pages**:
    - Go to **Settings > Pages**.
    - Under **Branch**, select `main` and `/ (root)`.
    - Click **Save**.
5. **Wait for Deployment**: Your site will be live at `https://<your-username>.github.io/privacy/`.

---

## ⚙️ URL Parameters Explained

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `app` | `Your-App-Name` | The name of your app. Use dashes (`-`) for spaces (e.g., `Astro-Photo` becomes `Astro Photo`). |
| `platform` | `android` | Displays Android-specific compliance and Google Play text. |
| `platform` | `ios` | Displays iOS-specific compliance and Apple Store text. |

---

## ✨ Features
- **No 404 Errors**: Uses query strings (`?app=`) instead of subdirectories to ensure compatibility with GitHub Pages.
- **Auto-Formatting**: Automatically converts `My-App-Name` into `My App Name` for a clean display.
- **Compliance Ready**: Includes sections for data collection, third-party services, and platform-specific legal requirements.
- **Responsive Design**: Looks great on desktop and mobile (for in-app viewing).

---

## ⚖️ Legal Disclaimer
This project is a general template. It is your responsibility to ensure the content matches your specific data collection and privacy practices. For apps handling sensitive data, legal review is recommended.

## 📄 License
MIT License - Free to use for personal or commercial mobile applications.