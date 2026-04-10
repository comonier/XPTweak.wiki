# XP Rain Guide 🌧️

XPTweak allows you to create massive XP Rain events in specific regions of your world.

### Setup Instructions:
1.  **Select the area**: Use the WorldEdit wand (`//wand`) to select the corners.
2.  **Define the region**: Run `/rg define xp_arena`.
3.  **Add the flag**: Run `/rg flag xp_arena xpt-rain allow`.
4.  **Configure the plugin**: Open `config.yml` and set `region-name: "xp_arena"`.

### Scheduling:
You can set multiple times in `config.yml` (24h format). The plugin will automatically broadcast alerts (if enabled) and trigger the rain even if the server is empty.
