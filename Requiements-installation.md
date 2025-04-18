
## Requirements list
1. [Python 3.10 or newer](https://github.com/Hacaric/Minecraft-2D-Clone/wiki/Requiements-installation#installing-python-and-pip)
2. [Pygame library](https://github.com/Hacaric/Minecraft-2D-Clone/wiki/Requiements-installation#installing-pygame)

---

## Installing Python and pip
**First, check if Python is installed:**
* **Windows:** `python --version`
* **Linux:** `python --version` or `python3 --version`
* **macOS:** `python --version`

*If Python is installed, you will see something like:* `Python 3.13.0`. *If the second number is 10 or greater, you're good to go. Otherwise, you'll need to install a newer version of Python.*

### Operating Systems
* [Windows](https://github.com/Hacaric/Minecraft-2D-Clone/wiki/Requiements-installation#windows-10-or-11)
* [macOS](https://github.com/Hacaric/Minecraft-2D-Clone/wiki/Requiements-installation#macos)
* [Linux](https://github.com/Hacaric/Minecraft-2D-Clone/wiki/Requiements-installation#linux)

### **Windows 10 or 11**
#### Install Python
1. Visit the official [Python download site](https://www.python.org/downloads/).
2. Download the installer.
3. Run the installer.
4. Make sure to check the box `Add Python to PATH` during installation.

#### Install pip
1. Open the command line (Press `Win+R`, type `cmd`, and press Enter).
2. Run the command:
   ```bash
   python -m ensurepip --upgrade
   ```
   if it doesnt work, try ```py -m ensurepip --upgrade```

### **macOS**
#### Basic Installation Steps
Unfortunately, I am not familiar with the complete process of installing software on macOS. For detailed guidance, consider searching for tutorials on YouTube. Here are some basic steps to follow:

1. Visit the [Python download site](https://www.python.org/downloads/macos/).
2. Download the latest version.
3. Run the installer and follow the steps to install Python.

### **Linux**
1. Open the terminal.
2. Run the appropriate commands for your distribution:

#### **Debian/Ubuntu-based distributions:**
```bash
sudo apt update
sudo apt install python3 python3-pip -y
```

#### **Arch-based distributions:**
```bash
sudo pacman -Syu
sudo pacman -S python python-pip
```

#### **Fedora-based distributions:**
```bash
sudo dnf update -y
sudo dnf install python3 python3-pip -y
```

## Installing Pygame
1. Open the terminal.
2. Run:
   ```bash 
   pip install pygame
   ```
   or 
   ```bash 
   pip3 install pygame
   ```
   depending on what you have installed.
