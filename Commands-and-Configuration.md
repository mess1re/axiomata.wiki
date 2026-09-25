# Commands and Configuration

## Give a blueprint

Permission level 2 is required.

```text
/axiomata blueprint give <blueprint>
/axiomata blueprint give <blueprint> <quality>
/axiomata blueprint give <blueprint> <quality> <targets>
```

`quality` is `clean`, `plain`, `hasty` or `sloppy`. Omitting it gives a plain blueprint. Blueprint IDs and quality values have command suggestions.

Examples:

```text
/axiomata blueprint give siegeworks:arcballista
/axiomata blueprint give siegeworks:arcballista clean @p
```

## Server config

The per-world file is:

```text
world/serverconfig/axiomata-server.toml
```

Section: `[construction]`

| Key | Default | Range | Meaning |
| --- | ---: | ---: | --- |
| `hitsPerItem` | 1.0 | 0.05–20 | Derived base hits per allocated item |
| `minStageHits` | 3 | 1–1000 | Minimum hits for any stage |
| `maxStageHits` | 100 | 1–1000 | Maximum hits for any stage |
| `hitCooldownTicks` | 8 | 0–1200 | Delay between accepted hits from one builder |

Minecraft runs at 20 ticks per second. Restart the world or server after editing the file.
