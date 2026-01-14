# SmashCloud

A Minecraft plugin that adds a Thunder Cloud item inspired by Mario Kart's lightning cloud mechanic for SMASH minigame.

## Features

- **Thunder Cloud Item**: Right-click a golden block to activate
- **Visual Countdown**: Blocks appear above all other players' heads (white and yellow alternating)
- **Lightning Strike**: After 5 seconds, lightning strikes all affected players
- **Debuff Effects**: Hit players suffer from levitation, blindness, confusion, and slowness for 5 seconds

## Requirements

- Minecraft 1.16.5
- Spigot/Paper 1.16.5

## Installation

1. Download the latest `SmashCloud-1.0.0.jar` from releases
2. Place the jar file in your server's `plugins` folder
3. Restart your server

## Commands

- `/cloud [player]` - Give Cloud item to yourself or specified player
  - Permission: `smashcloud.give` (default: op)

## Permissions

- `smashcloud.give` - Allows giving Cloud items (default: op)
- `smashcloud.use` - Allows using Cloud items (default: true)

## How to Use

1. Get a Cloud item using `/cloud` command
2. Right-click with the golden block in hand
3. Watch as clouds appear above all other players
4. After 5 seconds, lightning strikes them with debuff effects!

## Building from Source

```bash
git clone https://github.com/4xiz/SmashCloud.git
cd SmashCloud
mvn clean package
```

The compiled jar will be in the `target` folder.

## Author

- **4xiz**

## License

This project is open source and available for use in accordance with standard open source practices.

## Support

For issues, questions, or suggestions, please open an issue on GitHub.
