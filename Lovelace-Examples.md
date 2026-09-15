# 🎨 Lovelace Dashboard Examples

Here are some YAML snippets you can copy directly into your Home Assistant Lovelace dashboards to create a beautiful aviation control panel.

~~### New dashboard JS card V1.0 beta~~
~~Thanks for the data (Bruh).~~


<img width="1598" height="783" alt="NEWCARD" src="https://github.com/user-attachments/assets/6a94d54e-b2c9-41f1-9356-d0f1b9048d95" />
0


### NEW DASHBOARD RELEASED V2.0.3 Non JS
<img width="1213" height="832" alt="{C6D30107-83AB-4493-9368-2624F654A40D}" src="https://github.com/user-attachments/assets/d8e3b5dd-6b2e-47ef-b15a-537162b26f19" />

Look at the first plane entry u can now see as well the spotted time in purple, i sadly have only one during the screen capture. 
U can see below them it shows N/A as i applied the v2.0.3 update :)

### 1. The aswome dashboard! And yes this use the latest ZERO BLOAT CONFIG! U keep the data even after a reboot!
```
type: custom:flex-table-card
title: 📡 SkyRadar Fusion
icon: mdi:airplane-clock
strict: false
sort_by:
  - distance_meter-
max_rows: 50
entities:
  include: sensor.skyradar_fusion_current_in_area
css:
  table+: |
    border-collapse: collapse;
    width: 100%;
  tbody tr:nth-child(even):
    background-color: rgba(255,255,255,0.03);
  tbody tr:hover:
    background-color: rgba(0,150,255,0.08);
  th:
    padding: 10px 6px;
    font-size: 13px;
    font-weight: 700;
    border-bottom: 1px solid var(--divider-color);
    text-transform: uppercase;
    letter-spacing: 0.04em;
  td:
    padding: 8px 6px;
    vertical-align: middle;
    border-bottom: 1px solid rgba(255,255,255,0.06);
card_mod:
  style: |
    ha-card {
      border-radius: 18px;
      padding: 12px;
      background:
        linear-gradient(
          145deg,
          rgba(20,20,30,0.95),
          rgba(35,35,50,0.90)
        );
      backdrop-filter: blur(10px);
      box-shadow: 0 6px 18px rgba(0,0,0,0.35);
    }
columns:
  - name: ""
    data: recent_aircraft
    align: center
    modify: |
      x.api_photo_url ? `<img src="${x.api_photo_url}"
          style="
            width:72px;
            height:48px;
            object-fit:cover;
            border-radius:10px;
            box-shadow:0 2px 8px rgba(0,0,0,.45);
          ">`
      : `<div style="
            font-size:28px;
            opacity:.7;
          ">✈️</div>`
  - name: Flight
    data: recent_aircraft
    modify: |
      ` <div style="line-height:1.3;">
        <div style="
          font-weight:700;
          font-size:15px;
          color:var(--primary-text-color);
        ">
          ${x.flight ? x.flight.trim() : "Unknown"}
        </div>

        <div style="
          font-size:12px;
          color:var(--secondary-text-color);
        ">
          ${x.r || "N/A"} • ${x.hex || ""}
        </div>
      </div> `
  - name: Aircraft
    data: recent_aircraft
    modify: |
      ` <div style="line-height:1.35;">
        <span style="
          background:rgba(0,150,255,.15);
          color:#4db8ff;
          padding:3px 8px;
          border-radius:999px;
          font-family:monospace;
          font-size:12px;
          font-weight:600;
        ">
          ${x.t || "UNK"}
        </span>

        <div style="
          margin-top:4px;
          font-size:12px;
          color:var(--secondary-text-color);
        ">
          ${x.desc || "Unknown aircraft"}
        </div>
      </div> `
  - name: Route
    data: recent_aircraft
    modify: |
      ` <div style="line-height:1.35;">
        <div style="
          font-weight:600;
          color:#7dd3fc;
        ">
          ${x.fr24_route || "Unknown Route"}
        </div>

        <div style="
          font-size:12px;
          color:var(--secondary-text-color);
          margin-top:3px;
        ">
          🛫 ${x.airport_origin_name || "Unknown"}
        </div>

        <div style="
          font-size:12px;
          color:var(--secondary-text-color);
        ">
          🛬 ${x.airport_destination_name || "Unknown"}
        </div>
      </div> `
  - name: Airline
    data: recent_aircraft
    modify: |
      ` <div style="line-height:1.3;">
        <div style="
          font-weight:600;
          color:#facc15;
        ">
          ${x.airline || "Private"}
        </div>

        <div style="
          font-size:11px;
          color:var(--secondary-text-color);
        ">
          ${x.air_category || ""}
        </div>
      </div> `
  - name: Flight Data
    data: recent_aircraft
    modify: |
      ` <div style="line-height:1.4;">
        <div>
          ✈️ ${x.alt_baro
            ? Math.round(x.alt_baro * 0.3048).toLocaleString() + " m"
            : "Ground"}
        </div>

        <div style="font-size:12px;color:var(--secondary-text-color);">
          🚀 ${x.gs
            ? Math.round(x.gs * 1.852) + " km/h"
            : "0 km/h"}
        </div>

        <div style="font-size:12px;color:var(--secondary-text-color);">
          📍 ${x.distance_meter
            ? (x.distance_meter / 1000).toFixed(1) + " km"
            : "-"}
        </div>
        
        <div style="font-size:11px;color:#a855f7;font-weight:600;margin-top:2px;">
          🕒 ${x.spotted_time ? new Date(x.spotted_time).toLocaleTimeString([], {hour: '2-digit', minute:'2-digit', second:'2-digit'}) : "N/A"}
        </div>
      </div> `
  - name: V/S
    data: recent_aircraft
    align: center
    modify: |
      x.baro_rate ? `
        <div style="
          color:${x.baro_rate > 0 ? "#22c55e" : "#ef4444"};
          font-weight:700;
        ">
          ${x.baro_rate > 0 ? "▲" : "▼"}
          ${Math.abs(x.baro_rate)}
        </div>
        <div style="
          font-size:11px;
          color:var(--secondary-text-color);
        ">
          fpm
        </div>
      ` : "-"
  - name: Arrival
    data: recent_aircraft
    modify: |
      ` <div style="line-height:1.35;">
        <div style="font-size:13px;">
          ⏱️ ${x.fr24_estimated_arrival
            ? x.fr24_estimated_arrival.split(' ')[1]
            : "N/A"}
        </div>

        <div style="
          font-size:11px;
          color:var(--secondary-text-color);
        ">
          STD ${x.fr24_scheduled_arrival
            ? x.fr24_scheduled_arrival.split(' ')[1]
            : "-"}
        </div>
      </div> `
  - name: SQK
    data: recent_aircraft
    align: center
    modify: |
      x.emergency && x.emergency !== "none" ? `<span style="
          color:white;
          background:#dc2626;
          padding:4px 8px;
          border-radius:8px;
          font-weight:700;
        ">
          ${x.squawk}
        </span>`
      : `<span style="
          background:rgba(255,255,255,.08);
          padding:4px 8px;
          border-radius:8px;
          font-family:monospace;
        ">
          ${x.squawk || "-"}
        </span>`
```



### 2. The Watchlist Control Panel
Use this `entities` card to add or remove flights from your tracked list on the fly.

```yaml
type: entities
title: "Airspace Watchlist Controls"
show_header_toggle: false
entities:
  - entity: text.skyradar_fusion_tracker_add_to_track
    name: "🚀 Target Flight Lock"
  - entity: text.skyradar_fusion_tracker_remove_from_track
    name: "🗑️ Release Flight Lock"
  - entity: button.skyradar_fusion_tracker_clear_additional_tracked
    name: "🧹 Wipe Target Registry"
```
### 2. Simple Live tracking card
```yaml
type: map
title: Live Radar
entities:
  - device_tracker.skyradar_fusion_klm1410
  - device_tracker.skyradar_fusion_afr123
```

(Remember: The integration dynamically forces the removal of entities when they land or leave, so your map will clean itself up automatically!)