# Brute

[< Bloater](Bloater) · [Enemies](Enemies) · [Office Worker Zombie >](Office-Worker-Zombie)

<img src="https://raw.githubusercontent.com/m4bwav/pixel-horde/main/docs/images/zombies/brute.png" alt="Brute" width="300">

**Look:** giant in a prison jumpsuit and chains.

| | |
|---|---|
| Kind | Boss |
| Tone | Boss |
| Health | 900 |
| Speed | 42 |
| Melee damage | 35 |
| Spawn class | `npc_pixelhorde_s2` |

## Behaviour

Twice the size of a walker, with 900 health. Roars and shakes the ground when it first sees you, then slams: 35 crush damage within 150 units, a cloud of dust, a screen shake and a knock-back.

## Shared by every zombie
- Rises from the ground when spawned, then idles, wanders and chases.
- Three attacks picked at random: an overhead claw, a lunging bite and a double swipe.
- Three deaths: falls on its back, face down, or slumps to its knees. The body stays a while, then fades.
- Bleeds where you hit it and leaves splats on walls and floors.
- Headshots do extra damage, and a killing headshot pops the head off.
- Its own groans, alerts, pain and death sounds, pitched to its tone.

Spawn it from the spawn menu: **NPCs > Pixel Horde > Brute**, or in the console: `ent_create npc_pixelhorde_s2`.

Want a zombie like this one but different? [Request a zombie](https://github.com/m4bwav/pixel-horde/issues/new?template=zombie-request.md).
