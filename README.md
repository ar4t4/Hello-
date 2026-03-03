# Hello — Community Networking Android App

> **LinkedIn Project Description (copy-paste ready)**
> 
> Use the sections below to fill in your LinkedIn **Projects** section or craft a LinkedIn **post**.

---

## 📋 LinkedIn Project Entry

**Project Name:** Hello – Community Networking & Offline Communication App

**Association:** Personal Project / Independent Developer

**Start Date – End Date:** *(add your dates)*

**Project URL / GitHub:** *(add your repo link)*

---

### Description (for LinkedIn "Projects" section — copy this):

```
Hello is a feature-rich Android community networking app built entirely in Java 
that enables people to connect, communicate, and collaborate — even without an 
internet connection.

🔑 Key Features:

• 🏘️ Community Management — Create and join communities with admin controls, 
  join request workflows, and member management.

• 💬 Real-Time Online Chat — Group and one-on-one messaging powered by Firebase 
  Realtime Database with live updates.

• 📡 Bluetooth Offline Chat — Peer-to-peer offline messaging over Bluetooth when 
  there is no internet, with a WhatsApp-style chat UI.

• 🌐 Bluetooth Mesh Network — Advanced multi-hop message routing that lets users 
  communicate beyond direct Bluetooth range by relaying messages through 
  intermediate devices (User A ↔ User B ↔ User C), with automatic route 
  discovery and duplicate-message prevention.

• 🤖 AI Chat Assistant — Integrated Google Gemini AI to answer questions on 
  health, blood donation, and community topics directly inside the chat.

• 🩸 Blood Donor Search — Find and connect with blood donors within a community.

• 💰 Fundraising Module — Create and manage community fundraising campaigns.

• 📅 Events Management — Organize community events with scheduling and 
  WorkManager-based push reminders.

• 📍 Location Sharing — Share and view member locations on Google Maps.

• 🔐 Face Verification — Selfie-based identity verification using ML Kit 
  Face Detection and CameraX.

• ☁️ Media Uploads — Profile pictures and media handled via Cloudinary CDN.

🛠️ Tech Stack:
Android (Java) · Firebase (Auth, Realtime DB, Firestore, Storage) · 
Google Gemini AI · Bluetooth Classic & Mesh Networking · Google Maps SDK · 
ML Kit Face Detection · CameraX · Cloudinary · Retrofit / OkHttp · 
WorkManager · Material Design 3 · Glide
```

---

## 🚀 LinkedIn Post (copy-paste ready)

```
🎉 Excited to share my latest Android project — Hello App! 🚀

Hello is a community networking app I built from scratch in Java that solves 
a real problem: how do you keep a community connected even when the internet 
goes down?

Here's what I built:

✅ Community platform with create/join, member management & admin controls  
✅ Real-time online group chat powered by Firebase  
✅ Bluetooth offline chat — no internet, no problem  
✅ Bluetooth Mesh Network — messages hop from device to device, extending 
   communication range far beyond a single Bluetooth link  
✅ Google Gemini AI assistant for health & community Q&A  
✅ Blood donor search within communities  
✅ Fundraising campaigns & event management with push reminders  
✅ Live member location sharing on Google Maps  
✅ Face verification using ML Kit & CameraX  
✅ Cloudinary-powered media uploads  

🛠️ Tech Stack:
Android · Java · Firebase · Google Gemini AI · Bluetooth Mesh Networking · 
Google Maps · ML Kit · CameraX · Cloudinary · Retrofit · WorkManager · 
Material Design 3

The Bluetooth Mesh feature was the most challenging and rewarding part — 
implementing multi-hop routing, loop prevention, automatic route discovery, 
and network healing from scratch in pure Android Java was a great learning 
experience.

💡 The goal: give communities a resilient communication tool that works 
anywhere — online or offline.

Would love to hear your thoughts! Feel free to connect if you're working on 
anything in offline-first mobile apps or mesh networking. 👇

#AndroidDevelopment #Java #Firebase #BluetoothMesh #GeminiAI #MobileApps 
#OpenSource #OfflineFirst #CommunityApp #MaterialDesign #MLKit
```

---

## 🛠️ Tech Stack Summary

| Category | Technologies |
|---|---|
| **Language** | Java |
| **Platform** | Android (min SDK 28 / Android 9+) |
| **Backend & Auth** | Firebase Auth, Realtime Database, Firestore, Storage |
| **AI** | Google Gemini AI API |
| **Connectivity** | Bluetooth Classic, Bluetooth Mesh (custom multi-hop) |
| **Maps & Location** | Google Maps SDK, Google Play Location Services |
| **Computer Vision** | ML Kit Face Detection, CameraX |
| **Media** | Cloudinary CDN, Glide, Picasso |
| **Networking** | Retrofit 2, OkHttp 4 |
| **Background Tasks** | WorkManager |
| **UI** | Material Design 3, ConstraintLayout, RecyclerView |

---

## ✨ Feature Highlights

### Bluetooth Mesh Network
The standout feature of Hello is its custom **Bluetooth Mesh Network**:
- Each device can maintain connections to **multiple peers simultaneously**
- Messages are automatically **routed across hops** to reach distant nodes
- Built-in **duplicate detection** prevents message loops
- **Heartbeat system** monitors node health and triggers automatic reconnection
- Supports up to **10 hops** for maximum network reach

### AI-Powered Assistant
An integrated **Google Gemini AI** assistant answers community-specific queries:
- Blood donation eligibility and process guidance
- Health and wellness information
- Community event and volunteer support
- Graceful fallback mode when offline

### Offline-First Design
Hello is built to work **without internet**:
- Bluetooth direct chat for one-on-one offline messaging
- Bluetooth Mesh for group offline communication
- Local session message history

---

## 🚦 Getting Started

1. Clone the repository
2. Add your `google-services.json` from Firebase Console
3. Set your Gemini API key in `app/build.gradle.kts`:
   ```kotlin
   buildConfigField("String", "GEMINI_API_KEY", "\"YOUR_API_KEY_HERE\"")
   ```
4. Build and run on a device with Android 9+ (API 28+)

---

## 📸 Screenshots

*(Add screenshots of the Dashboard, Bluetooth Chat, Mesh Network, and AI Chat screens here)*

---

## 📄 License

This project is for educational and portfolio purposes.
