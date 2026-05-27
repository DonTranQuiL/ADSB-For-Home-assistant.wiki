# 🌍 The Hybrid Engine & FR24 Overhead Bubble

SkyRadar Fusion uses a **Hybrid Engine**. It pulls raw, ultra-fast telemetric data from local ADS-B networks and enriches specific targets with high-resolution data from the FlightRadar24 API.

Because FR24 limits the amount of API calls you can make, we developed the **Overhead Bubble** to protect your IP address while still giving you amazing dashboard data.

### How the Overhead Bubble Works
In your integration Options, you can define an `FR24 Overhead Bubble Radius` (e.g., 3000 meters). 

When an aircraft enters your primary Zone (e.g., 10km), it is counted. But when it breaches the tighter 3km Overhead Bubble, the Hybrid Engine wakes up and requests FR24 data (Origin, Destination, Airline, ETA, and Photos) for that specific aircraft.

### Surgical API Control
You can control exactly which aircraft types are allowed to trigger the FR24 API within the bubble using the checkboxes in the configuration menu:
*   ✅ **Enrich Commercial Flights:** Airliners like Boeing and Airbus. (Highly recommended)
*   ✅ **Enrich Private Aircraft:** Business jets and small Cessnas.
*   ✅ **Enrich Helicopters:** Rotorcraft.

*Note: Explicitly tracked targets and Global Emergencies ALWAYS receive FR24 enrichment, regardless of the bubble or checkboxes.*