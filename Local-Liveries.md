# 🗺️ Local Liveries & Custom Aircraft Icons

Sometimes, external photo APIs draw a blank for specific experimental hulls, private jets, or military assets. SkyRadar Fusion allows you to inject your own local `.png` files to use as map icons!

### How to set up Custom Liveries

1. Navigate to your Home Assistant core file system.
2. Go to `/config/custom_components/skyradar_fusion/`
3. Create a new folder structure inside the integration folder so it looks like this: `www/planes/`
4. Drop transparent `.png` files inside that folder.
5. **Crucial:** Name the file exactly matching the official uppercase ICAO type signature of the aircraft (e.g., `/planes/B77W.png` or `/planes/A320.png`).

### How it works
The tracking maps will cleanly prioritize looking in your local `/planes/` folder first. If it finds a match, it uses your custom image. If not, it falls back to the dynamic Material Design Icons (like `mdi:airplane-takeoff`).