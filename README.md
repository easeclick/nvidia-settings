# nvidia-sync

Save and restore NVIDIA Control Panel settings via a public GitHub repository.

Useful for diskless systems where settings are lost on every reboot.

## Requirements

- Windows 10/11
- Python 3.10+
- Git for Windows
- NVIDIA Profile Inspector

## Install NVIDIA Profile Inspector

Download from: https://github.com/Orbmu2k/nvidiaProfileInspector

Extract `nvidiaProfileInspector.exe` to any folder. The default path is:
`C:\Program Files\NVIDIA Profile Inspector\nvidiaProfileInspector.exe`

## Setup

```bash
# Clone this repo
git clone <this-repo-url>
cd nvidia-sync

# Install dependencies
pip install -r requirements.txt

# Configure your public GitHub repo
nvidia-sync config --repo https://github.com/<username>/nvidia-settings.git

# Optional: set NVIDIA Profile Inspector path if not in default location
nvidia-sync config --inspector "C:\\Path\\To\\nvidiaProfileInspector.exe"
```

Create the GitHub repo first (public), for example:
`https://github.com/<username>/nvidia-settings.git`

## Usage

```bash
# Save current settings (profile name includes a shared token)
nvidia-sync save --name "desktop-001-1234567890" --description "My desktop"

# Restore settings
nvidia-sync load --name "desktop-001-1234567890"

# List all saved profiles
nvidia-sync list

# Show profile details
nvidia-sync show --name "desktop-001-1234567890"

# Delete a profile
nvidia-sync delete --name "desktop-001-1234567890"
```

## Why token in profile name?

The repo is public so anyone can clone it. By embedding a shared token in the profile name, only people who know the token can upload new profiles. Downloads/restores work without any auth.

## Network issues

```bash
# Use HTTP proxy
nvidia-sync save --name "desktop-001-1234567890" --proxy http://127.0.0.1:7890

# Use GitHub mirror
nvidia-sync config set github_repo https://ghproxy.com/https://github.com/<username>/nvidia-settings.git
```

## Notes

- This tool saves and restores **NVIDIA Profile Inspector** profiles (`.nip` files).
- It does not touch the Windows registry or `C:\ProgramData\NVIDIA Corporation\Drs`.
- Run the terminal/command prompt as Administrator when using `load`.
"# nvidia-settings" 
