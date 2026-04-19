# Smart Health Monitoring & Appointment 🩺

[![Android Version](https://img.shields.io/badge/Android-7.0%2B-green.svg)](https://developer.android.com)
[![Firebase](https://img.shields.io/badge/Firebase-Powered-orange.svg)](https://firebase.google.com)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A comprehensive Android application designed to bridge the gap between patients and healthcare. **Smart Health** provides real-time health tracking, seamless doctor appointments, and proactive medicine reminders in one elegant interface.

---

## 🌟 Key Features

### 🩺 Health & Fitness Suite
- **Health Tracker**: Monitor your daily vitals and activities.
- **BMI Calculator**: Quickly assess your body mass index.
- **Water Tracker**: Stay hydrated with logged daily intake.
- **Fitness Monitoring**: Track your steps and exercise routines.
- **Medical ID**: Store vital medical information for emergencies.

### 📅 Appointment Management
- **Doctor Discovery**: Browse and search through a list of specialized doctors.
- **Easy Booking**: Schedule appointments with just a few taps.
- **History Tracking**: Keep a record of all your past and upcoming consultations.

### 💊 Proactive Care
- **Medicine Reminders**: Never miss a dose with automated local notifications.
- **Digital Reports**: View and manage your health reports and prescriptions.
- **First Aid Guide**: Quick access to essential life-saving instructions.

### 🚨 Safety & Emergency
- **Emergency SOS**: Immediate triggers for help when you need it most.
- **Admin Dashboard**: Specialized interface for healthcare providers to manage doctors and appointments.

---

## 🛠️ Technology Stack

- **Platform**: Android (Java)
- **Minimum SDK**: 24 (Android 7.0 Nougat)
- **Target SDK**: 34 (Android 14)
- **Backend**: Firebase Realtime Database & Authentication
- **Data Visualization**: MPAndroidChart
- **Architecture**: Model-View-Controller (MVC)

---

## 📸 Screenshots

| Dashboard | Booking | Health Stats |
| :---: | :---: | :---: |
| ![Dashboard Placeholder](https://via.placeholder.com/200x400?text=Dashboard) | ![Booking Placeholder](https://via.placeholder.com/200x400?text=Booking) | ![Stats Placeholder](https://via.placeholder.com/200x400?text=Stats) |

---

## 🚀 Getting Started

### Prerequisites
- Android Studio (Hedgehog or newer)
- JDK 17+
- A Firebase project

### Installation
1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/your-username/smart-health-app.git
    ```
2.  **Firebase Setup**:
    - Follow the detailed steps in [FIREBASE_SETUP.md](./FIREBASE_SETUP.md).
    - Place your `google-services.json` in the `app/` directory.
3.  **Build**:
    - Open the project in Android Studio.
    - Follow the [BUILD_INSTRUCTIONS.md](./BUILD_INSTRUCTIONS.md) for detailed compilation steps.

---

## 📂 Project Structure

```text
app/src/main/java/com/smarthealth/app/
├── activities/       # Screen implementations (Auth, Health, Appointments)
├── adapters/         # RecyclerView adapters for lists
├── models/           # Data objects (User, Doctor, Medicine)
├── receivers/       # Alarm & Notification receivers
├── services/         # Background services
└── utils/            # Helper classes and formatting
```

---

## 🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
*Developed with ❤️ for a healthier world.*
