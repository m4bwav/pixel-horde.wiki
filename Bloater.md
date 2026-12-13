# Bloater

[< Spitter](Spitter) · [Enemies](Enemies) · [Brute >](Brute)

<img src="https://raw.githubusercontent.com/m4bwav/pixel-horde/main/docs/images/zombies/bloater.png" alt="Bloater" width="300">

**Look:** swollen body covered in glowing boils.

| | |
|---|---|
| Kind | Special |
| Tone | Special |
| Health | 120 |
| Speed | 50 |
| Melee damage | 0 |
| Spawn class | `npc_pixelhorde_s1` |

## Behaviour

Walks up to you, swells over four frames and bursts: a blast of 45 damage within 220 units that hurts zombies too. It also bursts when killed, so shoot it from a distance.

## Shared by every zombie
- Rises from the ground when spawned, then idles, wanders and chases.
- Three attacks picked at random: an overhead claw, a lunging bite and a double swipe.
- Three deaths: falls on its back, face down, or slumps to its knees. The body stays a while, then fades.
- Bleeds where you hit it and leaves splats on walls and floors.
- Headshots do extra damage, and a killing headshot pops the head off.
- Its own groans, alerts, pain and death sounds, pitched to its tone.

Spawn it from the spawn menu: **NPCs > Pixel Horde > Bloater**, or in the console: `ent_create npc_pixelhorde_s1`.

Want a zombie like this one but different? [Request a zombie](https://github.com/m4bwav/pixel-horde/issues/new?template=zombie-request.md).
