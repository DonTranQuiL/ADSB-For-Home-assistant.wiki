# 🚨 Global Emergency & Military Radars

SkyRadar Fusion isn't limited to your local neighborhood. You can tap into worldwide events directly from your Options menu.

### Global Emergency Radar (Squawk 7700)
When an aircraft experiences an in-flight emergency, the pilot tunes the transponder to a universal code: `7700`. 
*   **How it works:** When enabled, the integration continuously scans the global airspace for this code.
*   **What happens:** Any aircraft squawking 7700 instantly gets a dedicated `device_tracker` entity on your map, fully enriched with FR24 data, along with its live distance relative to your home coordinates.

### Global Military Radar
*   **How it works:** Scans the global airspace for active tactical airframes.
*   **What happens:** Generates live map trackers for all active military assets. 
*   *Note: Military flights are inherently blocked from FlightRadar24, so the Hybrid Engine intelligently skips FR24 enrichment for these targets to save API calls.*