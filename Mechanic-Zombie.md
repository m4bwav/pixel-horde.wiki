# Mechanic Zombie

[< Scientist Zombie](Scientist-Zombie) · [Enemies](Enemies) · [Hazmat Suit Zombie >](Hazmat-Suit-Zombie)

<img src="https://raw.githubusercontent.com/m4bwav/pixel-horde/main/docs/images/zombies/mechanic-zombie.png" alt="Mechanic Zombie" width="300">

**Look:** mechanic in grease-stained blue coveralls holding a wrench.

| | |
|---|---|
| Kind | Walker |
| Tone | Scary |
| Health | 90 |
| Speed | 55 |
| Melee damage | 18 |
| Spawn class | `npc_pixelhorde_z17` |

## Behaviour

Heavy hitter. The first time it sees you it roars twice, then sprints at 1.8 times its speed for 4 seconds.

## Shared by every zombie
- Rises from the ground when spawned, then idles, wanders and chases.
- Three attacks picked at random: an overhead claw, a lunging bite and a double swipe.
- Three deaths: falls on its back, face down, or slumps to its knees. The body stays a while, then fades.
- Bleeds where you hit it and leaves splats on walls and floors.
- Headshots do extra damage, and a killing headshot pops the head off.
- Its own groans, alerts, pain and death sounds, pitched to its tone.

Spawn it from the spawn menu: **NPCs > Pixel Horde > Mechanic Zombie**, or in the console: `ent_create npc_pixelhorde_z17`.

Want a zombie like this one but different? [Request a zombie](https://github.com/m4bwav/pixel-horde/issues/new?template=zombie-request.md).
