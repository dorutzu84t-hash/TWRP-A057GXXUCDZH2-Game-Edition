# 🎮 Custom TWRP with Built-in Terminal Games (Samsung Galaxy A05s - SM-A057G)

A modified version of **TWRP Recovery** for the **Samsung Galaxy A05s (SM-A057G)** that **boots directly into the Terminal**, featuring built-in CLI (command-line) mini-games!

---

## ✨ Features
* **Direct Terminal Boot:** Starts straight into the TWRP command-line shell upon boot.
* **Built-in Terminal Games:** Play mini-games directly inside recovery without needing Android booted.
* **Easy Launch:** Simple one-command launcher script integrated into `/sbin`.

---

## 🕹️ How to Play
Once TWRP boots directly into the terminal, run the following command to launch the game:

```bash
sh /sbin/joc
```

*(Follow the on-screen instructions/controls in the terminal to play. To exit or restart recovery, type `reboot recovery` or `reboot`).*

---

## 📸 Screenshots
*(Upload photos of your phone running the game in TWRP terminal here)*

---

## ⚠️ Disclaimer
* Flashing a custom recovery **will void your warranty** and permanently trip **Knox (0x1)**.
* **Make a full backup** of your important data and stock `recovery.img` before flashing.
* **I am not responsible** for bricked devices or any damage caused to your phone. Flash at your own risk!

---

## 🚀 How to Flash (via Odin)
1. Download the `recovery.tar` file from the **[Releases](../../releases)** section.
2. Make sure your **Bootloader is unlocked** on your **Samsung Galaxy A05s (SM-A057G)**.
3. Boot your phone into **Download Mode** (Power off -> hold **Volume Up + Volume Down** and connect USB cable to PC).
4. Open **Odin** on your PC, click the **AP** button, and select the downloaded `recovery.tar` file.
5. In Odin's **Options** tab, **uncheck Auto Reboot**, then click **Start**.
6. Once it says **PASS**, hold **Power + Volume Down** to force restart, then immediately hold **Power + Volume Up** to boot directly into your new Custom TWRP Terminal!

---

## 🙏 Credits
* **TWRP Team** for the base recovery
* Developed & modified by **[dorutzu84t-hash](https://github.com)**


![image alt](https://github.com/dorutzu84t-hash/TWRP-A057GXXUCDZH2-Game-Edition/blob/0e0455ee73bd95c0b86b8ef3e6215e663cb29c903e7afe5cb0b9eb91eebc1b82/images.png)
