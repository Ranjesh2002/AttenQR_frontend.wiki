**AttenQR **is a mobile application that simplifies attendance tracking using QR code scanning. Designed for educational institutions or workplaces, it enables efficient, contactless, and real-time attendance management.

Key Features:

User login and registration

QR code generation for sessions (for teachers)

QR code scanning for attendance (for students)

Real-time attendance records

Cross-platform support via Expo (React Native)

## 🚀 Getting Started
Prerequisites
Node.js & npm

Expo CLI: npm install -g expo-cli

Git

Android/iOS device or emulator

## Installation
1. bash
1. Copy
1. Edit
1. git clone https://github.com/your-username/qr-attendance-system.git
1. cd qr-attendance-system
1. npm install
1. expo start

## Running on Your Device
Install Expo Go from Google Play or Apple App Store.
Run expo start in your terminal.
Scan the QR code using the Expo Go app.

## 📱 Features
### 🔐 User Authentication
Login and register with email and password
Role-based access (Admin/Teacher vs. Student)

### 📷 QR Code Scanning
Students scan a QR code to mark their attendance
QR scanner built with expo-camera and expo-barcode-scanner

### 🧾 Attendance Records
Backend (e.g., Firebase or Express.js) stores attendance logs
View past records and filter by date/session

### 🧑‍🏫 Admin Panel
Generate QR codes per session
View who has attended and export data

## ⚙️ Technologies Used
<html>
<body>
<!--StartFragment--><html><head></head><body>
Stack | Technology
-- | --
Frontend | React Native (Expo)
Backend | Node.js / Firebase (choose based on your setup)
Database | Firebase Firestore / MongoDB
UI | Bootstrap or custom styles
QR Scanning | expo-barcode-scanner
Auth | Firebase Auth / JWT

</body></html><!--EndFragment-->
</body>
</html>