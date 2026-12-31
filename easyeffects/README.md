# EasyEffects Audio Configuration for Lenovo Legion 5 Pro

Tested on **Lenovo Legion 5 Pro 16ACH6H** (Ubuntu 26.04).

## Installation (EasyEffects)

Copy the contents of the `irs` and `output` directories into your local EasyEffects configuration folder (paths may vary slightly depending on whether you use the native package or Flatpak):

* **Native package:** `~/.config/easyeffects/` (or `~/.local/share/easyeffects/`)
* **Flatpak:** `~/.var/app/com.github.wwmm.easyeffects/config/easyeffects/`

Then open **EasyEffects**, select the preset under **Presets → Output**, and enable **Background Service** (*Enable service mode* and *Autostart on login*) in **Preferences** so the profile loads automatically on boot.

## Alternative: Pure PipeWire Filter-Chain (No GUI / Zero Switching Lag)

If you don't want to run EasyEffects in the background, or if the slight delay when switching audio outputs (e.g., speakers ↔ headphones) bothers you, you can convert this EasyEffects preset into a standalone **PipeWire filter-chain** using the `ee_to_pipewire.py` script from [antoinecellerier/speaker-tuning-to-easyeffects](https://github.com/antoinecellerier/speaker-tuning-to-easyeffects):

```bash
git clone https://github.com
cd speaker-tuning-to-easyeffects
python3 ee_to_pipewire.py
