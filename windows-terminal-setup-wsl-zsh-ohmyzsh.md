# Complete Guide: Mac-like Terminal Experience on Windows

This guide will help you set up a terminal environment on Windows that closely mimics macOS, using WSL2 (Windows Subsystem for Linux) with Ubuntu, Zsh, and Oh My Zsh.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Install WSL2 and Ubuntu](#install-wsl2-and-ubuntu)
3. [Install Zsh and Oh My Zsh](#install-zsh-and-oh-my-zsh)
4. [Configure Zsh with Plugins](#configure-zsh-with-plugins)
5. [Set Up Your .zshrc](#set-up-your-zshrc)
6. [Configure Timezone](#configure-timezone)
7. [Set as Default Terminal System-Wide](#set-as-default-terminal-system-wide)
8. [Install Development Tools](#install-development-tools)
9. [Windows Terminal Customization](#windows-terminal-customization)
10. [Tips and Tricks](#tips-and-tricks)
11. [Quick Reference](#quick-reference)
12. [Troubleshooting](#troubleshooting)

---

## Prerequisites

- Windows 10 version 2004+ or Windows 11
- Administrator access
- Internet connection

---

## Install WSL2 and Ubuntu

### Step 1: Enable WSL

Open **PowerShell as Administrator** and run:

```powershell
# Install WSL2 with Ubuntu (default distribution)
wsl --install

# Or install Ubuntu specifically
wsl --install -d Ubuntu
```

### Step 2: Restart Your Computer

After installation completes, restart Windows.

### Step 3: Set Up Ubuntu

After restart, Ubuntu will launch automatically:

1. Create a username (e.g., `sumit`)
2. Create a password
3. Confirm password

### Step 4: Set Ubuntu as Default WSL Distribution

```powershell
# Check installed distributions
wsl --list --verbose

# Set Ubuntu as default
wsl --set-default Ubuntu
```

### Step 5: Update Ubuntu

Open Ubuntu and run:

```bash
sudo apt update && sudo apt upgrade -y
```

---

## Install Zsh and Oh My Zsh

### Step 1: Install Zsh

```bash
sudo apt install zsh git curl wget -y
```

### Step 2: Install Oh My Zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

When prompted, type `Y` to set Zsh as your default shell.

### Step 3: Verify Installation

Close and reopen your terminal. You should see the Oh My Zsh welcome message and a new prompt.

---

## Configure Zsh with Plugins

### Install Essential Plugins

```bash
# zsh-autosuggestions (suggests commands as you type)
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# zsh-syntax-highlighting (highlights valid/invalid commands)
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

# conda-zsh-completion (if you use Conda)
git clone https://github.com/esc/conda-zsh-completion ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/conda-zsh-completion
```

---

## Set Up Your .zshrc

### Create/Edit .zshrc

```bash
nano ~/.zshrc
```

### Basic Configuration

Replace the contents with this template:

```bash
# =============================================================================
#                         OH MY ZSH CONFIGURATION
# =============================================================================
export ZSH="$HOME/.oh-my-zsh"

# Theme
ZSH_THEME="robbyrussell"

# Plugins
plugins=(
    git
    docker
    zsh-autosuggestions
    zsh-syntax-highlighting
    conda-zsh-completion
    aws
)

source $ZSH/oh-my-zsh.sh

# Custom prompt with timestamp (IST)
PROMPT='%{$fg[yellow]%}[%D{%H:%M:%S}]%{$reset_color%} %{$fg[green]%}%n%{$reset_color%}:%{$fg[cyan]%}%(4~|.../%3~|%~)%{$reset_color%} $(git_prompt_info)➜ '

# =============================================================================
#                              ENVIRONMENT VARIABLES
# =============================================================================
export PATH="$HOME/bin:$PATH"

# =============================================================================
#                                   ALIASES
# =============================================================================
alias ll='ls -lah'
alias la='ls -A'
alias l='ls -CF'
alias cls='clear'

# Git aliases (if not using Oh My Zsh git plugin)
# alias gs='git status'
# alias ga='git add'
# alias gc='git commit'
# alias gp='git push'

# =============================================================================
#                              WELCOME MESSAGE
# =============================================================================
echo "✨ Terminal loaded! Welcome to Ubuntu WSL"
```

### Save and Apply

Press `Ctrl + X`, then `Y`, then `Enter` to save.

Apply changes:
```bash
source ~/.zshrc
```

---

## Configure Timezone

Set your timezone to IST (or your local timezone):

```bash
# Set timezone to India Standard Time
sudo timedatectl set-timezone Asia/Kolkata

# Verify
timedatectl

# Check current time
date
```

For other timezones, list available zones:
```bash
timedatectl list-timezones
```

---

## Set as Default Terminal System-Wide

### 1. Windows Terminal (Recommended)

#### Install Windows Terminal (if not already installed)

Download from Microsoft Store or:
```powershell
winget install Microsoft.WindowsTerminal
```

#### Configure as Default

1. Open **Windows Terminal**
2. Press `Ctrl + ,` (Settings)
3. **Startup** section:
   - **Default profile**: Select **Ubuntu**
   - **Default terminal application**: Select **Windows Terminal**
4. Click **Save**

#### Set as Windows Default Terminal

1. Press `Win + I` (Windows Settings)
2. Go to **Privacy & Security** → **For developers**
3. Under **Terminal**, select **Windows Terminal**

### 2. VS Code

#### Method 1: Settings UI

1. Open VS Code
2. Press `Ctrl + ,` (Settings)
3. Search: `terminal.integrated.defaultProfile.windows`
4. Select **Ubuntu (WSL)** from dropdown

#### Method 2: settings.json

1. Press `Ctrl + Shift + P`
2. Type: `Preferences: Open User Settings (JSON)`
3. Add:

```json
{
  "terminal.integrated.defaultProfile.windows": "Ubuntu (WSL)",
  "terminal.integrated.profiles.windows": {
    "Ubuntu (WSL)": {
      "path": "wsl.exe",
      "args": ["-d", "Ubuntu"]
    }
  }
}
```

#### Install WSL Extension

1. Open Extensions (`Ctrl + Shift + X`)
2. Search: **WSL**
3. Install **Remote - WSL** by Microsoft

### 3. JetBrains IDEs (IntelliJ, PyCharm, WebStorm, etc.)

1. Go to **File** → **Settings** (`Ctrl + Alt + S`)
2. Navigate to **Tools** → **Terminal**
3. **Shell path**: Change to:
   ```
   wsl.exe -d Ubuntu
   ```
4. Click **OK**

### 4. Visual Studio

1. **Tools** → **Options**
2. **Environment** → **Terminal**
3. Add new profile:
   - **Name**: WSL Ubuntu
   - **Shell location**: `C:\Windows\System32\wsl.exe`
   - **Arguments**: `-d Ubuntu`
4. Set as default

---

## Install Development Tools

### AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
rm -rf aws awscliv2.zip

# Verify
aws --version
```

### Java & Maven

```bash
# Install OpenJDK 17
sudo apt install openjdk-17-jdk -y

# Install Maven
sudo apt install maven -y

# Verify
java -version
mvn -version
```

### Node.js (via nvm)

```bash
# Install nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Reload shell
source ~/.zshrc

# Install Node.js LTS
nvm install --lts

# Verify
node -v
npm -v
```

### Python (Miniconda)

```bash
# Download Miniconda
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

# Install
bash Miniconda3-latest-Linux-x86_64.sh

# Follow prompts, then reload shell
source ~/.zshrc

# Verify
conda --version
```

### Docker

Docker Desktop for Windows integrates with WSL2 automatically:

1. Download **Docker Desktop** from https://www.docker.com/products/docker-desktop/
2. Install and enable **WSL 2 backend** during setup
3. In Docker Desktop settings, enable your Ubuntu distribution

### Kafka

```bash
# Download Kafka
wget https://downloads.apache.org/kafka/3.6.1/kafka_2.13-3.6.1.tgz

# Extract
tar -xzf kafka_2.13-3.6.1.tgz

# Move to home directory
mv kafka_2.13-3.6.1 ~/kafka

# Clean up
rm kafka_2.13-3.6.1.tgz

# Add to .zshrc
echo 'export KAFKA_HOME="$HOME/kafka"' >> ~/.zshrc
echo 'export PATH="$KAFKA_HOME/bin:$PATH"' >> ~/.zshrc

source ~/.zshrc
```

---

## Windows Terminal Customization

### Install a Nerd Font (for icons and symbols)

1. Download **Cascadia Code Nerd Font** or **FiraCode Nerd Font**:
   - https://github.com/ryanoasis/nerd-fonts/releases

2. Extract and install the `.ttf` files (right-click → Install)

3. In Windows Terminal settings (`Ctrl + ,`):
   - Go to **Profiles** → **Ubuntu**
   - **Appearance** → **Font face**: Select your Nerd Font
   - **Font size**: 11 or 12

### Color Scheme

Windows Terminal has built-in themes. Try:
- **One Half Dark**
- **Solarized Dark**
- **Campbell Powershell**

Or create custom schemes in `settings.json`.

### Acrylic Background (macOS-like transparency)

1. Windows Terminal Settings → **Profiles** → **Ubuntu**
2. **Appearance**:
   - **Background opacity**: 85-95%
   - **Enable acrylic material**: On

### Starting Directory

Set to your home directory:

1. **Profiles** → **Ubuntu**
2. **Starting directory**: `\\wsl$\Ubuntu\home\sumit` (replace `sumit` with your username)

Or leave as default (`~`)

---

## Tips and Tricks

### File System Navigation

```bash
# Your Linux home directory
cd ~                    # /home/sumit

# Access Windows files
cd /mnt/c/Users/sumit   # Your Windows home
cd /mnt/c/              # C:\ drive
cd /mnt/d/              # D:\ drive

# Create workspace
mkdir -p ~/workspaces
```

### Access WSL Files from Windows

In Windows Explorer, type:
```
\\wsl$\Ubuntu\home\sumit
```

Or from WSL, open current directory in Explorer:
```bash
explorer.exe .
```

### Copy Files Between Windows and WSL

```bash
# Copy from Windows to WSL
cp /mnt/c/Users/sumit/file.txt ~/

# Copy from WSL to Windows
cp ~/file.txt /mnt/c/Users/sumit/
```

### Performance Tips

> [!IMPORTANT]
> For best performance, keep your projects in the WSL filesystem (`~/workspaces`), not in `/mnt/c/`. Accessing Windows files from WSL is slower.

### Backup Your .zshrc

```bash
# Backup
cp ~/.zshrc ~/.zshrc.backup

# Restore
cp ~/.zshrc.backup ~/.zshrc
```

### Update WSL

```bash
# Update Ubuntu packages
sudo apt update && sudo apt upgrade -y

# Update WSL itself (in PowerShell)
wsl --update
```

### Shutdown WSL

```powershell
# Shutdown all WSL instances
wsl --shutdown

# Restart specific distribution
wsl -d Ubuntu
```

---

## Quick Reference

### Common Commands

| Command | Description |
|---------|-------------|
| `wsl` | Launch default WSL distribution |
| `wsl -d Ubuntu` | Launch Ubuntu specifically |
| `wsl --shutdown` | Shutdown all WSL instances |
| `wsl --list --verbose` | List installed distributions |
| `wsl --set-default Ubuntu` | Set default distribution |
| `explorer.exe .` | Open current directory in Windows Explorer |

### File Paths

| Location | Path |
|----------|------|
| WSL Home | `/home/sumit` or `~` |
| Windows C: | `/mnt/c/` |
| Windows User | `/mnt/c/Users/sumit` |
| WSL from Windows | `\\wsl$\Ubuntu\home\sumit` |

### Keyboard Shortcuts (Windows Terminal)

| Shortcut | Action |
|----------|--------|
| `Ctrl + Shift + T` | New tab |
| `Ctrl + Shift + W` | Close tab |
| `Ctrl + Tab` | Next tab |
| `Ctrl + Shift + D` | Duplicate tab |
| `Ctrl + ,` | Settings |
| `Alt + Shift + D` | Split pane |
| `Ctrl + Shift + F` | Find |

---

## Troubleshooting

### WSL not starting

```powershell
# Check WSL status
wsl --status

# Update WSL
wsl --update

# Restart WSL
wsl --shutdown
wsl
```

### Time sync issues

```bash
# Sync time
sudo systemctl restart systemd-timesyncd

# Or restart WSL
exit
# Then in PowerShell: wsl --shutdown
```

### Slow file access

> [!TIP]
> Keep your projects in WSL filesystem (`~/workspaces`), not in `/mnt/c/`. Cross-filesystem access is slower.

### Zsh not loading

```bash
# Check default shell
echo $SHELL

# Set Zsh as default
chsh -s $(which zsh)

# Reload
source ~/.zshrc
```

---

## Next Steps

Now that you have a Mac-like terminal on Windows, you can:

1. ✅ Migrate your macOS `.zshrc` configurations
2. ✅ Set up your development workspaces in `~/workspaces`
3. ✅ Install project-specific tools (Kafka, databases, etc.)
4. ✅ Configure Git with your credentials
5. ✅ Set up SSH keys for GitHub/GitLab
6. ✅ Customize your prompt with themes like Powerlevel10k

---

## Additional Resources

- [WSL Documentation](https://docs.microsoft.com/en-us/windows/wsl/)
- [Oh My Zsh](https://ohmyz.sh/)
- [Windows Terminal Documentation](https://docs.microsoft.com/en-us/windows/terminal/)
- [Nerd Fonts](https://www.nerdfonts.com/)

---

**Congratulations! You now have a powerful Mac-like terminal experience on Windows!** 🎉
