# Gravebreak

Gravebreak is a crypt survival shooter. One knight, six waves, and a horde that
keeps coming. Your weapons aim and fire on their own, so your job is to keep
moving: weave through skeletons, runners, and spitters, grab the shards they drop, and
build a loadout strong enough to bring down the tyrant waiting at the end.

Between waves, pick stat boosts and spend shards in the crypt shop. Merge
duplicate weapons into higher ranks, and turn the horde's own bullets against it
with Reversal. Play directly in your browser on desktop or mobile. No download
needed.

**Play Gravebreak:** link coming soon.

## How to play

- Move with **WASD** or the **arrow keys**. On touch screens, press and drag
  anywhere in the arena.
- Weapons aim and fire automatically. Pick your first weapon to start a run.
- Defeated enemies drop **shards**. Shards give you XP and are also spent in the shop.
- After each wave, choose a stat boost, then buy weapons and relics in the shop.
- Equip up to six weapons. Two copies of the same weapon and rank combine into a
  higher rank (up to rank 4).
- Each kill has a 5% chance to restore 3 HP, up to your maximum.
- Kills and close dodges charge **Reversal**. At full charge, press **Space** or
  tap **Reversal** to turn nearby enemy bullets into your own. Return four or
  more at once to Overdrive your weapons for 2.5 seconds.
- Once per run, a lethal hit leaves you at 1 HP and fills Reversal.
- Survive all six waves and defeat the tyrant to win.
- Press **P** or **Esc** to pause. The game also pauses when the tab is hidden.

### Difficulty

| Mode | What changes |
| --- | --- |
| Standard | Six shorter waves with enemy fire and room to recover. |
| Nightmare | Crossfire from the walls, faster volleys, tougher enemies, and less recovery. |

In Nightmare, red beams show where the walls will fire. Step out of the marked
lanes before the volleys cross.

### Weapons

| Weapon | Behavior |
| --- | --- |
| Bone Repeater | Rapid single shots. |
| Cinder Scattergun | A wide fan of short-range pellets. |
| Witch Lance | Pierces up to three targets in a line. |
| Frost Nail | Pierces two enemies and slows them. |
| Crypt Mortar | Lobs a shell that bursts on impact. |

## Run locally

Open `index.html` in a modern browser. No install, build step, or server is
required. For a local server, run this from the repository folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Licensing

Based on [ShadyPaw/GraveBreak](https://github.com/ShadyPaw/GraveBreak), revision
`1cae1b0d4b53323e1da3577163ab89653d92fc18`. See [CHANGES.md](CHANGES.md).

The source snapshot does not include a project-wide license. This update does
not assign one. No third-party code or fonts are bundled; see
[third-party notices](THIRD_PARTY_NOTICES.md).
