Use at your own risk. The simulators are no substitute for in-game testing,
and Draconic reactor explosions are permanent.

## Credits

- Dashboard layout inspired by [drmon](https://github.com/acidjazz/drmon)
  (MIT).
- The field-feedback trim was prompted by
  [marten229's fork](https://github.com/marten229/CC-Draconic-Reactor-Manager)
  of the original version, whose in-game fixes added field-error
  correction and kept safety checks from firing during start-up.
- The Extreme/Bigger Reactors approach (rods following an energy-buffer band,
  support for both mods' APIs) was inspired by
  [ReactorController](https://github.com/Kasra-G/ReactorController)
  (MIT, © 2021 Kasra Ghaffari), and the turbine spin-up and coil handling by
  [extremereactorcontrol](https://gitlab.com/seekerscomputercraft/extremereactorcontrol)
  (MIT). The control laws here are written from scratch.
- Built for [CC: Tweaked](https://github.com/cc-tweaked/CC-Tweaked) (by
  SquidDev and contributors), the continuation of Dan200's
  [ComputerCraft](https://github.com/dan200/ComputerCraft).
- The `obsidian` theme and screen layouts were designed with
  [Google Stitch](https://stitch.withgoogle.com) from the brief in
  [docs/ui/stitch_prompt.md](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/docs/ui/stitch_prompt.md).
- End-to-end testing and the screenshots in `docs/ui/craftos/` use
  [CraftOS-PC](https://www.craftos-pc.cc) by **JackMacWindows**
  ([MCJack123](https://github.com/MCJack123);
  [craftos2](https://github.com/MCJack123/craftos2), MIT, © 2019-2024
  JackMacWindows), a ComputerCraft emulator, with its
  [ROM package](https://github.com/MCJack123/craftos2-rom) (ComputerCraft
  Public License / MPL-2.0 / MIT). Those screenshots show CraftOS-PC's
  rendering of this program. No CraftOS-PC code is included in this
  repository: `tools/craftos/` only drives an installed copy.

## License

MIT. See [LICENSE](https://github.com/owzo/CC-Tweaked-Draconic-Manager/blob/main/LICENSE).
