# 🎨 Lovelace Dashboard Examples

Here are some YAML snippets you can copy directly into your Home Assistant Lovelace dashboards to create a beautiful aviation control panel.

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