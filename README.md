# 🚀 AirLab: Interactive Wi-Fi Security & Deauthentication Attack Simulator

## 📡 Overview

AirLab is an interactive, simulation-driven web application designed to teach Wi-Fi fundamentals and wireless attack concepts — from absolute basics to advanced deauthentication attacks.

Unlike traditional tutorials, AirLab focuses on **understanding how Wi-Fi works internally** and how attackers exploit protocol-level weaknesses.

> 🧠 Learn the protocol → Identify the flaw → Understand the attack

---

## 🎯 Learning Philosophy

AirLab is built on a core cybersecurity principle:

* Do NOT start with tools
* Do NOT memorize commands
* First understand how systems behave normally
* Then understand how trust is abused

This approach helps learners move from **tool users → protocol thinkers**.

---

## 🧩 What This Project Covers

* Wi-Fi as radio communication
* IEEE 802.11 protocol behavior
* Wi-Fi frames and communication lifecycle
* Authentication vs encryption
* WPA/WPA2 handshake logic
* Design flaws in management frames
* Deauthentication attack workflow
* Handshake capture & offline cracking concepts
* Real-world constraints (hardware, monitor mode)
* Modern defenses (802.11w / PMF)

---

## 🎮 Key Features

* ⚡ Fully interactive simulations (not static content)
* 📡 Real-time packet and signal visualization
* 🧠 Step-by-step attack reasoning
* 🎯 Decision-based learning (think like an attacker)
* 🛡️ Defense simulation (PMF toggle)
* 🔍 Frame-level inspection and analysis
* 🤖 Automated attack flow visualization

---

## 🧠 Modules Breakdown

| #  | Module                | Key Interaction                         |
| -- | --------------------- | --------------------------------------- |
| 1  | Wi-Fi Fundamentals    | Animated radio waves, wired vs wireless |
| 2  | Protocol Thinking     | Chaos mode (with vs without rules)      |
| 3  | Components & Identity | Interactive AP / SSID / BSSID mapping   |
| 4  | Wi-Fi Frames          | Frame builder (Mgmt / Control / Data)   |
| 5  | Connection Lifecycle  | Full beacon → deauth animation          |
| 6  | Auth vs Encryption    | “Is this protected?” challenge          |
| 7  | 4-Way Handshake       | Step-by-step visualization              |
| 8  | Design Flaw           | Fake vs real frame detection            |
| 9  | Hardware Reality      | Internal vs external adapter simulation |
| 10 | Monitor Mode          | Managed vs monitor mode toggle          |
| 11 | Tool Mental Model     | Drag-and-drop workflow builder          |
| 12 | Deauth Attack         | Full visual attack simulation           |
| 13 | Attack Workflow       | Attacker decision tree                  |
| 14 | Handshake Cracking    | Offline cracking simulation             |
| 15 | Wifite Automation     | Automated attack chain                  |
| 16 | PMF Defense           | Attack vs defense simulation            |
| 17 | Final Mental Model    | Build attack chain from memory          |

---

## 🧪 How It Works

AirLab simulates a Wi-Fi environment with three entities:

* 📡 Access Point (AP)
* 📱 Client Device
* 🕵️ Attacker (observer + injector)

### Example Flow:

1. AP broadcasts beacon frames
2. Client connects normally
3. Attacker observes traffic (monitor mode)
4. Fake deauthentication frame is injected
5. Client disconnects automatically
6. Client reconnects → handshake occurs
7. Handshake is captured
8. Offline password testing is simulated

> ⚠️ No real attacks are performed — everything is visual and educational.

---

## 🔬 Real-World Insight

AirLab also teaches practical constraints:

* Virtual machines cannot control Wi-Fi hardware directly
* External USB adapters are required for:

  * Monitor mode
  * Packet injection

This bridges the gap between **theory and real-world pentesting**.

---

## 🛠️ Tech Stack

* React.js (Component-based architecture)
* HTML5, CSS3, JavaScript
* Canvas / SVG for animations
* Framer Motion / GSAP for transitions

---

## 🎨 UI/UX

* Dark cybersecurity-themed interface
* Smooth animations and transitions
* Minimal text, maximum visual explanation
* Simulation-first design

---

## 🛡️ Ethical Use

This project is strictly for:

* Educational purposes
* Understanding wireless security concepts
* Learning how to defend systems

❌ No real attack commands
❌ No exploitation instructions

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/your-username/airlab.git

# Navigate to project
cd airlab

# Install dependencies
npm install

# Run the app
npm start
```

---

## 🎯 Who Is This For?

* Cybersecurity students
* Penetration testing beginners
* Trainers and instructors
* Anyone who wants to understand Wi-Fi beyond tools

---

## 💡 Future Enhancements

* 🔥 CTF-style challenges inside the app
* 🧪 Advanced Wi-Fi attacks (Evil Twin, Rogue AP)
* 📊 Attack analytics dashboard
* 🌐 Multi-user simulation labs

---

## 🤝 Contribution

Contributions are welcome!

If you have ideas for:

* New simulations
* Better visualizations
* Additional attack scenarios

Feel free to open an issue or submit a PR.

---

## ⭐ Final Thought

> “Wi-Fi attacks are not magic — they are the result of design decisions.”

AirLab helps you **see those decisions in action**.

---

## 👩‍💻 Author

**Nandhana K S**
Cybersecurity Researcher | Offensive Security | Lab Developer

---
