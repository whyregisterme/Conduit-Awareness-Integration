# Conduit Awareness Integration

Lightweight SkyrimNet add-on for **Conduit - Short-term Weapon Infusions**.

Nearby NPCs can notice a live conducted weapon (bio prompt), every Conduit cast is logged as a persistent event, and occasional narration fires when someone is around to see it.

## Requirements

- SkyrimNet (your current build)
- [Conduit - Short-term Weapon Infusions](https://www.nexusmods.com/skyrimspecialedition/mods/58023) (`Conduit.esp`)

## Install

1. Drop this folder into your mod manager (Vortex / MO2) as a new mod, **or** merge the `SKSE` folder into your Skyrim `Data` folder.
2. No `.esp` — SKSE/SkyrimNet paths only.
3. Restart the game (or reload SkyrimNet prompts/triggers if your build supports that).
4. If you previously installed an older version that shipped `conduit_weapon_cast_trigger.yaml`, disable or delete that trigger so it does not triple-fire with the new pair.

## Contents

| Path | What it does |
|------|----------------|
| `prompts/submodules/character_bio/0196_conduit_weapon.prompt` | Awareness while a Conduit MainEff is active (Fire / Frost / Shock / Healing / Arcane). |
| `config/triggers/conduit_weapon_cast_persistent.yaml` | `persistent_generic` on `CSTE__Conduit` cast — **100%**, always logs the act. |
| `config/triggers/conduit_weapon_cast_narration.yaml` | `direct_narration` on the same cast — **20%**, **120s** cooldown (tune in YAML or trigger UI). |

## Notes

- Element flavor comes from the **prompt** (`CSTE_*__MainEff`), not the cast triggers (avoids racing the effect apply).
- Safe if Conduit is missing: the prompt renders nothing; triggers simply never match.
- Does not change Conduit gameplay — prompt/trigger only.

## Credits

- Conduit by Arctal
- SkyrimNet by the SkyrimNet team
