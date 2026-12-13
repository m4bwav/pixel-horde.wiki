# Spitter

[< Skeleton Thin Zombie](Skeleton-Thin-Zombie) · [Enemies](Enemies) · [Bloater >](Bloater)

<img src="https://raw.githubusercontent.com/m4bwav/pixel-horde/main/docs/images/zombies/spitter.png" alt="Spitter" width="300">

**Look:** green hoodie, drooling acid.

| | |
|---|---|
| Kind | Special |
| Tone | Special |
| Health | 60 |
| Speed | 60 |
| Melee damage | 6 |
| Spawn class | `npc_pixelhorde_s0` |

## Behaviour

Keeps 160 to 380 units away and lobs a glowing green glob of acid every 2.5 seconds (range 750). The glob splashes and leaves a 64-unit acid puddle that burns for 3 seconds. Other zombies are spared.

## Shared by every zombie
- Rises from the ground when spawned, then idles, wanders and chases.
- Three attacks picked at random: an overhead claw, a lunging bite and a double swipe.
- Three deaths: falls on its back, face down, or slumps to its knees. The body stays a while, then fades.
- Bleeds where you hit it and leaves splats on walls and floors.
- Headshots do extra damage, and a killing headshot pops the head off.
- Its own groans, alerts, pain and death sounds, pitched to its tone.

Spawn it from the spawn menu: **NPCs > Pixel Horde > Spitter**, or in the console: `ent_create npc_pixelhorde_s0`.

Want a zombie like this one but different? [Request a zombie](https://github.com/m4bwav/pixel-horde/issues/new?template=zombie-request.md).
