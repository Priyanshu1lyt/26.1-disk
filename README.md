# Throwing Discs: Abilities

A Fabric addon for the **Throwing Discs** mod (Minecraft 26.1.x, Java 25).
It adds one ability to each existing disc. No new items are registered and the
original throw / ricochet / return mechanics are untouched.

| Disc | Ability |
| --- | --- |
| Copper | **Thunder Disc**: lightning strikes around the impact point for a few seconds |
| Iron | **Ultimate Effect Disc**: when the disc hits a mob/player, the THROWER gets Speed II, Jump Boost II and Invisibility |
| Gold | **Obsidian Cage Disc**: temporary obsidian cage around the hit target |
| Diamond | **Heart Disc**: gives the thrower 20 extra hearts for 10 seconds (Health Boost, filled instantly) |
| Netherite | **Wind Blast Disc**: knockback shockwave around the impact point |

## Requirements

- Minecraft 26.1.x, Fabric Loader 0.20.1+, Fabric API
- The base **Throwing Discs** mod (`throwing_discs`)
- JDK 25 to build

## Commands

`/discabilities cooldown <true|false>` (admins only) turns all ability cooldowns on or off.

## Config

Generated on first launch at `config/throwing_discs_abilities.properties`
(cooldowns, thunder radius/damage, cage duration, `heart.extra_hearts`, `heart.duration_ticks`, wind knockback, ...).

## Textures

The new disc textures are stored as base64 in `src/main/textures/*.png.b64` and decoded into
PNGs during the build (`decodeTextures` task in `build.gradle`).

## Building

```
./gradlew build
```

The jar is written to `build/libs/`. If `gradlew` is missing, run `gradle wrapper`
once (Gradle 9.x) to generate it. The mixin targets the base mod by name, so the
base mod is not needed to compile.

## License

All-Rights-Reserved (see `fabric.mod.json`). Author: NotHeartYT.
