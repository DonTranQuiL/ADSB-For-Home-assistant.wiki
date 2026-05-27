# 🎨 Lovelace Dashboard Examples

Here are some YAML snippets you can copy directly into your Home Assistant Lovelace dashboards to create a beautiful aviation control panel.

### NEW DASHBOARD SOON 
<img width="1131" height="796" alt="{078505C0-635D-4346-8B4A-1BA3389A0579}" src="https://github.com/user-attachments/assets/a021d8c0-586b-4ac3-a612-527bd53c8531" />


### 1. The Watchlist Control Panel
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