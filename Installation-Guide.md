# 📥 Installation Guide

The most efficient and recommended deployment method for SkyRadar Fusion is through **HACS** (Home Assistant Community Store).

### Step-by-Step HACS Installation

1. Open **HACS** in your Home Assistant sidebar and navigate to the **Integrations** panel.
2. Click the three dots (`...`) located in the upper right corner and select **Custom repositories**.
3. Input the repository web link: `https://github.com/DonTranQuiL/ADSB-For-Home-assistant`
4. Set the Category selector dropdown to **Integration** and hit **Add**.
5. Locate the newly added **SkyRadar Fusion** repository card and hit **Download**.
6. ⚠️ **Restart your Home Assistant instance.** This is crucial for loading the new Python modules into memory.

### Adding the Integration
Once Home Assistant has restarted:
1. Navigate to **Settings > Devices & Services**.
2. Click the **+ Add Integration** button in the bottom right.
3. Search for **SkyRadar Fusion** and select it.
4. Follow the on-screen configuration flow to set your primary boundary coordinates.