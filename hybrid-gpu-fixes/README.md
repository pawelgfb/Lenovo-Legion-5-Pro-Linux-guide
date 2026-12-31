# Hybrid GPU configuration for Lenovo Legion 5 Pro

On Ubuntu 26.04 (and probably other distributions), GNOME / GTK4 uses Vulkan as the default renderer. Starting any GTK application triggers GPU enumeration, which wakes up the NVIDIA RTX GPU. This causes a spike in power usage, and during 100 W USB-C charging, charging can temporarily drop (the laptop briefly draws more power than the charger can provide).

To **prevent** waking up the NVIDIA RTX GPU, add the following variables to `/etc/environment` (**without quotes**):

```bash
# Check the exact filename in /usr/share/vulkan/icd.d/ (often radeon_icd.json)
# Limits Vulkan GPU enumeration to AMD Radeon iGPU only
VK_DRIVER_FILES=/usr/share/vulkan/icd.d/radeon_icd.json

# Disables NVIDIA RTX GPU as a hardware decoder/encoder in GStreamer
# Syntax: feature:rank ('va*' elements use VA-API on AMD, 'nv*' elements use NVDEC/NVENC on NVIDIA)
GST_PLUGIN_FEATURE_RANK=vaav1dec:MAX,vah264dec:MAX,vah265dec:MAX,vavp8dec:MAX,vavp9dec:MAX,vampeg2dec:MAX,vajpegdec:MAX,vah264enc:MAX,vah265enc:MAX,vaav1enc:MAX,nvav1dec:NONE,nvh264dec:NONE,nvh265dec:NONE,nvjpegdec:NONE,nvmpeg2videodec:NONE,nvmpeg4videodec:NONE,nvmpegvideodec:NONE,nvvp8dec:NONE,nvvp9dec:NONE,nvh264enc:NONE,nvh265enc:NONE,nvav1enc:NONE,vulkanvp9device1dec:NONE,vulkanh264dec:NONE,vulkanh265dec:NONE

```
(Note: If you prefer adding this to ~/.profile instead of /etc/environment, remember to prepend export and wrap the GST_PLUGIN_FEATURE_RANK value in single quotes '...'.)

Using this config together with the Power Saver profile will minimize charging interruptions on a 100 W USB-C charger.

Before running any game or application that requires Vulkan on the NVIDIA GPU, override VK_DRIVER_FILES for that specific process (e.g., in Steam launch options or terminal):
```bash
VK_DRIVER_FILES=/usr/share/vulkan/icd.d/nvidia_icd.json %command%
```