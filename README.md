<h2 align="center">
PYTHON OutlookPopup
</h2>

---

<div align="center">
<img alt="Red ticket alert popup" src="./assets_readme/images/background.png" />
</div>

<br/>

<div align="center">

<a href="https://forthebadge.com"><img alt="forthebadge" src="https://forthebadge.com/images/badges/built-with-love.svg" height="35" /></a> &nbsp;
<a href="https://forthebadge.com"><img alt="forthebadge" src="https://forthebadge.com/images/badges/made-with-python.svg" height="35" /></a> &nbsp;
<a href="https://forthebadge.com"><img alt="forthebadge" src="https://forthebadge.com/images/badges/open-source.svg" height="35" /></a> &nbsp;
<a href="https://make.powerautomate.com"><img alt="Power Automate" src="https://img.shields.io/badge/Power_Automate-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white" height="35" /></a>

</div>

---

## About the Project

This project shows a **red popup** in the middle of the screen as soon as a ticket email lands in a chosen **Outlook** folder.

The main goal is to **never miss a ticket**: the alert stays on top of every window until it is handled.

The new Outlook has no COM access, so a **Power Automate** flow writes each email to a file in **OneDrive**, and a small **Python** script watches that folder. No authentication, no external dependency.

---

## Features

* ✅ Red popup, centered and **always on top**
* ✅ **Delete** button: the alert is handled and never comes back
* ✅ **Remind me** button (or closing the window): the alert comes back **5 minutes** later
* ✅ Folder checked every **20 seconds**
* ✅ **Auto-start** and auto-restart with the Windows Task Scheduler
* ✅ **Standard library only** (Tkinter, Pathlib)
* ✅ Works for **Teams** too, with a second flow writing to the same folder

---

## How It Works

```text
Email received → Outlook rule → "Ticket" folder
              → Power Automate → .txt file in OneDrive/Alerts
              → OneDrive sync → Python script → 🔴 popup
```

---

## Documentation

The full setup guide (Outlook rule, Power Automate flow, scheduled task) is available here:

➡️ [Doc/fr.md](./Doc/fr.md) *(French)*

It covers:

* Outlook rule and **Power Automate** flow setup
* **Task Scheduler** configuration
* Known limitations and troubleshooting

---

## Project Structure

```text
PYTHON-OutlookPopup/
├── assets_readme/   # README images
├── Doc/             # Setup guide
└── script.py        # Folder watcher + popup
```

---

## Installation

### Requirements

* **Windows** with **Python 3**
* **OneDrive** synced on the PC, with an `Alerts` folder at its root
* A **Power Automate** account

### Setup

```bash
git clone https://github.com/Rudze/PYTHON-OutlookPopup
cd PYTHON-OutlookPopup
```

Set the watched folder in `script.py`:

```python
PATH = Path("C:/Users/<user>/OneDrive - <organization>/Alerts")
```

Run it:

```bash
py script.py
```

### Auto-start

Run the script every 5 minutes with **pythonw.exe** (no console). Windows never starts a second instance.

```powershell
schtasks /Create /TN "OutlookPopup" /SC MINUTE /MO 5 /F /TR "'C:\path\to\pythonw.exe' 'C:\path\to\script.py'"
```

---

## Example Use Cases

* 🎫 Never miss a **support ticket** assigned to your group
* 💬 Get the same alert for **Teams** messages
* 🔔 Turn any **important email** into a blocking reminder

---

## Roadmap

* 💬 **Teams** alerts with a second Power Automate flow
* ⏱️ Non-blocking reminders
* 🔐 Error handling (file locked by OneDrive)
* 📊 Log file

---

## Contact

If you have any questions, feel free to reach out at contact@rudydavid.fr

---

### Show Your Support

Give a ⭐ if you like this project!
