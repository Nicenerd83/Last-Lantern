# 🏮 Last Lantern

A top-down survivor-like where your light is your weapon and your life.
Survive the night until dawn. Built with Godot 4 for PC, with Android/iOS to follow.

![Screenshot placeholder](docs/screenshot.png)

## Gameplay

- Move to survive; your lantern automatically burns nearby shadows.
- Your light radius is your health. Don't let it shrink to nothing.
- Collect embers, level up, and choose upgrades.
- Survive 10 minutes and defeat the dawn boss.

## Status

🚧 Early development. See the roadmap below.

## Roadmap

- [x] Project setup
- [ ] Player movement and lantern light
- [ ] Basic enemy + auto-damage
- [ ] Ember pickups and level-up menu
- [ ] 5 upgrades
- [ ] Waves and difficulty scaling
- [ ] Boss fight
- [ ] Sound and music
- [ ] PC release (itch.io / Steam)
- [ ] Touch controls (virtual joystick)
- [ ] Android build
- [ ] iOS build

## Getting started

### Requirements
- [Godot 4.x](https://godotengine.org/download) (standard version)
- Git

### Run the game
```bash
git clone https://github.com/<your-username>/last-lantern.git
cd last-lantern
```
1. Open Godot, click **Import**, and select `project.godot`.
2. Press **F5** to play.

### Controls (PC)
| Action | Input |
|--------|-------|
| Move | WASD / Arrow keys |
| Dash | Space |
| Pause | Esc |

## Building

Use **Project → Export** in Godot. Export presets for Windows, Linux, macOS and
Android will be added as the project matures. Exported builds go in `builds/`
(git-ignored).

## Contributing

Ideas and bug reports are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Code is released under the [MIT License](LICENSE).
Art and audio may have separate licenses; see `assets/CREDITS.md`.
