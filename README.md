# RDR2 v1.00 • 60 FPS at 1080p on PS5

[Kodzinho](https://github.com/Kodzinho) adapted [armanate’s runtime patcher](https://github.com/armanate/rdr2-60fps-runtime-patcher) for the **European release of Red Dead Redemption 2 (CUSA08519)**.

## Tested configuration

| Setting | Value |
| --- | --- |
| Game | CUSA08519 · Europe |
| Game version | **01.00** · base game without updates |
| Console | PS5 · firmware 14.42 |
| PS5 video output | **1080p** |
| Frame rate target | **60 FPS** |

Kodzinho reported the patch working in gameplay with this setup. The verification message confirms the change to the frame pacing setting. Sustained frame rate was not measured separately.

## Compatibility

This adaptation targets the 1080p entry only. Other regions, firmware versions and 4K output have not been verified. For the updated game, see [armanate’s original project](https://github.com/armanate/rdr2-60fps-runtime-patcher).

[View the v1.00 source](https://github.com/Kodzinho/rdr2-60fps-runtime-patcher/blob/cusa08519-v1.00-1080p/src/rdr2-60fps.c) · [Read the upstream discussion](https://github.com/armanate/rdr2-60fps-runtime-patcher/pull/1)

## Credits

- **[Kodzinho](https://github.com/Kodzinho)** adapted and tested the European v1.00 build.
- **[armanate](https://github.com/armanate)** developed the upstream runtime patcher.
- **[KurohaXR](https://github.com/KurohaXR)**: the original tool, the crash
  research and the runtime-patch approach
- **Jao**: the 1.32 *Unlock FPS* patch
- **illusion**: [PS-Game-Patch](https://github.com/illusionyy/PS-Game-Patch)
- **OpenSourcereR**: [ps5debug-NG](https://github.com/OpenSourcereR-dev/ps5debug-NG)
  — `src/ptwalk.c` is ported from its `proc_ptwalk.c`, and it showed where the
  game version lives and how to reach game memory
- **John Törnblom**: [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) and elfldr

## License

**GPL-3.0-or-later** (see [LICENSE](LICENSE)). `src/ptwalk.c` is ported from
ps5debug-NG, which is GPL-3.0, so the combined payload is GPL-3.0; the rest is a
rewrite of KurohaXR's MIT code (MIT is GPL-compatible). Share the source with
any compiled `.elf`.

The [LICENSE](LICENSE) file carries the notices but not the full GPL text; add
it once with:

```bash
curl -L https://www.gnu.org/licenses/gpl-3.0.txt >> LICENSE
```

Experimental software, use it at your own risk. Not affiliated with Rockstar
Games or Sony.
