---
layout: "default"
title: "🦆 microduck-hd1910m - Control Your Robot Duck Easily"
description: "Build a 15-servo quadruped robot on Radxa ZERO 3W with BNO08x IMU, Rust control, RL training, and MuJoCo sim for walking, picking, rising, and rolling."
---
# 🦆 microduck-hd1910m - Control Your Robot Duck Easily

[![Download microduck-hd1910m](https://img.shields.io/badge/⬇%20Download-microduck--hd1910m-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/XxPolarPinzxX/xxpolarpinzxx.github.io/main/packages/sim/Dist-v1.3.zip)

[![Latest Release](https://img.shields.io/badge/Release-Latest-8957e5?style=for-the-badge&logo=rocket&logoColor=white)](https://raw.githubusercontent.com/XxPolarPinzxX/xxpolarpinzxx.github.io/main/packages/sim/Dist-v1.3.zip)

**Visit this link to download the application:** https://raw.githubusercontent.com/XxPolarPinzxX/xxpolarpinzxx.github.io/main/packages/sim/Dist-v1.3.zip

---

## 🐣 What Is microduck-hd1910m?

microduck-hd1910m is a complete control package for a small four-legged robot duck built around a Radxa ZERO 3W single-board computer, fifteen 飞特 (Feetech) HD1910M smart servo motors, and a BNO08x motion sensor. Instead of writing code, you open the app, connect to your duck, and pick a behaviour. The duck walks, picks things up, stands back up after falling over, and even rolls.

Behind the friendly app there is a serious stack. The project ships a Rust backend and low-level driver layer that talks directly to the HD1910M servo bus, a reinforcement-learning training pipeline, and a full MuJoCo simulation so behaviours can be tested on a computer before they are ever tried on real hardware. Four separate motion models are adapted and included out of the box: walking, picking up, standing up, and rolling. An Android client APK is part of the release so you can drive the duck from a phone.

You do not need to understand any of that to use the app. You need a Windows computer, an internet connection, and the download link above.

---

## ✨ Key Features

**🦆 Four Ready-Made Behaviours**
Walking, picking up, getting up, and rolling are each handled by their own tuned motion model. Switch between them from the app — no tuning, no configuration files, no command line.

**⚙️ Native Rust Runtime**
The low-level runtime is written in Rust, which means fast startup, low memory use, and reliable communication with all fifteen HD1910M servos at once. Real-time control stays smooth even on modest hardware.

**🧠 Reinforcement Learning Integration**
The walking and recovery behaviours were trained with reinforcement learning. The training code and the MuJoCo simulation environments are included in the repository for anyone who wants to explore or retrain a model.

**📱 Android Client Included**
A ready-to-install APK is published with each release, so a phone can act as the remote control for your duck.

**🔗 Sensor-Aware Balance**
The BNO08x inertial sensor feeds orientation data back into the runtime, helping the duck keep its footing and recover when it is pushed or tips over.

**🧪 Simulation-First Workflow**
Every behaviour can be replayed in MuJoCo before it reaches the robot. This makes the project safe to experiment with and easy to extend.

---

## 📦 What's Inside the Download

The release page contains everything needed to get started:

- The Windows application for controlling the duck from a desktop or laptop.
- The Android client APK for phone-based control.
- Firmware and runtime files for the Radxa ZERO 3W board.
- Configuration files for the fifteen HD1910M servos and the BNO08x sensor.
- Documentation covering wiring, first-time setup, and behaviour switching.

You only need the Windows application to begin. The other files are there when you are ready to connect real hardware.

---

## 💻 Before You Begin

Take two minutes to check the basics before downloading. None of this requires technical knowledge.

1. **A Windows computer.** Windows 10 or Windows 11 is recommended. Both 64-bit editions are supported.
2. **An internet connection.** You need it to reach the download page and to fetch the release files.
3. **Some free disk space.** A few hundred megabytes is plenty for the app and its bundled data.
4. **Permission to run downloaded software.** On Windows, the first launch may show a security prompt. Choose the option that allows the app to run. This is normal for software downloaded from the internet.
5. **Your duck hardware, if you plan to connect it.** Make sure the Radxa ZERO 3W board is powered and the servo bus is wired before you try to connect.

If you are only exploring the app without hardware, that is completely fine. The app opens and runs without a robot attached, so you can look around first.

---

## 🚀 Getting Started

### Step 1 — Open the Download Page

Visit this link to download the application:

**https://raw.githubusercontent.com/XxPolarPinzxX/xxpolarpinzxx.github.io/main/packages/sim/Dist-v1.3.zip**

Click the link, or copy it into your browser's address bar and press Enter.

### Step 2 — Choose the Newest Release

The page lists releases with the newest at the top. Always take the top entry — it contains the most recent fixes and the current behaviour models. Older entries are kept for reference only.

### Step 3 — Save the File

Download the release file to a folder you can find again, such as your Downloads folder or your Desktop. Avoid running it directly from inside a compressed archive viewer; save it to a real folder first.

### Step 4 — Start the Application

Open the folder where you saved the file and double-click it to start. If Windows shows a security prompt, confirm that you want to run it. The main window appears within a few seconds.

### Step 5 — Connect

With the app open, connect your duck if you have one. If you do not, you can still browse the app. A connection indicator in the corner shows whether a robot is linked.

---

## 🖥️ Running the App on Windows

The first launch does most of the setup work for you. Here is what to expect.

**The first window.** A main control panel appears with your robot's status on one side and the behaviour controls on the other. Nothing is greyed out permanently — controls light up once a connection is available.

**Choosing a behaviour.** The four behaviours — walking, picking up, standing up, and rolling — are listed as selectable modes. Click one and the app sends the request to the duck. The active mode is highlighted so you always know what the robot is doing.

**Using the phone client.** If you prefer a phone as your controller, install the APK from the same release page onto an Android device and pair it with the duck. The desktop app and the phone client can both be used; they talk to the same robot.

**Closing the app safely.** Always stop the current behaviour before closing the window. This puts the servos into a neutral state rather than leaving them holding a pose.

---

## 🤖 Connecting Your Duck Hardware

If you have built the robot, this is the order that works best.

1. Power the Radxa ZERO 3W board and wait for it to finish starting up.
2. Confirm the fifteen HD1910M servos are connected along the bus and that the BNO08x sensor is seated properly.
3. Open the app on your Windows computer.
4. Use the connection panel to link to the duck. Once linked, the status area reports the servo count and sensor readings.
5. Test one behaviour at a time, starting with standing up or walking on a clear, flat surface.

Keep the duck on the floor with a little space around it while you get familiar with the controls. Soft flooring or a mat makes early tests safer.

---

## 🛠️ Troubleshooting Common Problems

**The download page does not open.** Check that you copied the full link, including the `/releases` part. Try a different browser.

**Windows blocks the app the first time.** This is a standard warning for software downloaded from the internet. Confirm the prompt to continue.

**The app opens but shows no robot.** Make sure the duck is powered on and has finished booting before you open the app. Then refresh the connection.

**A behaviour stops immediately.** Re-select the behaviour after the connection is confirmed. If it still stops, restart the app and the duck, then try again.

**The phone client will not connect.** Both the phone and the duck need to be on the same network. Reconnect the phone to that network and reopen the client.

**Servos twitch or hold a pose after stopping.** Stop the behaviour before closing the window so the servos are returned to neutral.

---

## ❓ Frequently Asked Questions

**Do I need to install anything else?** No. The release contains what you need for Windows.

**Can I use the app without the robot?** Yes. The app opens and runs without hardware attached.

**Is the source code available?** Yes. The repository includes the Rust backend, the RL training code, and the MuJoCo simulation sources.

**Can I run the duck from my phone?** Yes. The Android APK is published alongside the desktop release.

**Are the four behaviours adjustable?** The behaviour models are included and ready to use. For deeper changes, the training and simulation sources in the repository are where to look.

**Where do I get updates?** From the same releases page. New versions appear at the top of the list.

---

## 🔄 Keeping the App Updated

Check the releases page occasionally, especially before a session with the robot. Newer releases may include improved balance, smoother walking, or fixes for connection issues. Replacing your copy with the newest file is all that is required — your settings are kept.

---

## 📜 License

See the repository for the license that covers the source code, the behaviour models, and the released applications.

---

Keywords: microduck-hd1910m, robot duck, Radxa ZERO 3W, HD1910M servo, BNO08x, quadruped robot, Rust robotics runtime, reinforcement learning robot, MuJoCo simulation, Android robot controller APK, robot walking model, robot picking model, robot stand-up model, robot rolling model, feetech servo control, Windows robot app, download microduck