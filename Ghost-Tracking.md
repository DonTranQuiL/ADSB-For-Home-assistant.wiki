# 👻 Offline Ghost Tracking

Want to track a flight before it even takes off? SkyRadar Fusion supports intelligent offline generation.

### How it Works
1. You type a callsign (e.g., `KLM1036`) into the **Target Flight Lock** text entity.
2. The aircraft is currently sitting at the gate, so its ADS-B transponder is off. The local radar feed returns absolutely nothing.
3. **The Magic:** SkyRadar Fusion creates a "Dummy" `device_tracker` entity anyway.
4. The Hybrid Engine reaches out to FlightRadar24 and says: *"Find me this flight, even if it's not in the air."*

### The Result
Before the plane even takes off, your dashboard entity will populate with:
*   The high-resolution photo of the aircraft.
*   The Origin and Destination airports.
*   The **Scheduled Departure Time**.
*   An `mdi:airplane-off` icon to indicate it is on the ground.

As soon as the plane pushes back and turns on its transponder, the integration seamlessly merges the live ADS-B coordinates with the ghost entity, and the plane starts moving on your map!