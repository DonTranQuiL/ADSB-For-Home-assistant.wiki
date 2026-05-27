# ⚙️ Initial Configuration & Tracking Modes

When you first add SkyRadar Fusion to Home Assistant, you will be prompted to choose a **Tracking Mode**.

### 1. Zone Tracking (Recommended)
This is the standard mode for monitoring the airspace around your home. 
*   **Latitude & Longitude:** Automatically defaults to your Home Assistant zone, but you can change it to any coordinates globally.
*   **Radius:** The metric boundary (in meters) of your primary radar zone. For example, `5000` equals a 5-kilometer radius around your coordinates.

*Note: Aircraft within this zone are counted in your sensors (e.g., `sensor.current_in_area`), but they do NOT generate individual map trackers to prevent database bloat.*

### 2. Target Tracking (Single Aircraft)
Use this mode if you want to deploy a dedicated instance specifically to track one unique airframe globally, regardless of where it flies.
*   **Identifier Type:** Choose between Callsign, Registration (Tail Number), or ICAO Hex.
*   **Identifier:** The exact code (e.g., `KLM1410`).

### Modifying Options Later
You do not need to reinstall the integration to change these settings! 
Simply go to **Settings > Devices & Services > SkyRadar Fusion** and click **Configure**. This opens the dynamic options flow where you can adjust radii, toggle global radars, and configure the FlightRadar24 enrichment.