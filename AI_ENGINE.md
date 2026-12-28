# Ned Kelly: Future Killer — AI Engine (v2.0 on top of the v1.8.1 build)

## v2.0 — line of sight, real cover, suppression, scaling (13 Dec 2026)

The v1.8.1 utility brain is still the foundation. v2.0 adds, on top of it:

- **Line-of-sight sighting — `hasLOS(x1, y1, x2, y2)`.** A robot only records
  a sighting when the straight line to the player crosses no wall. Walls now
  genuinely break contact: a robot behind a wall does not see you, does not
  hunt you, and cannot shoot through the wall (`enemyShoot` requires LOS).
  Wanted spotting is LOS-gated the same way — hiding behind a building is a
  real tactic now.
- **Real cover — `nearestRealCover(t)`.** When a hurt robot picks the `cover`
  goal, `brainAct` sends it to the nearest rock, building or tree whose far
  side is hidden from the player (checked with `hasLOS`), not to a random
  point. A robot in cover holds still, crouches, and regains a little health
  (1 hp per second, up to 1 hp total) before rejoining the fight.
- **Suppression + pincer — `scoreGoals` now scores `suppress` at 95** (it was
  60, so it could never beat `hunt`). A distractor with a living flanker
  squadmate, squad knowledge fresh, and the player 4–8 cells away picks
  `suppress`: it closes to ~6 cells, plants itself, and fires faster
  (`enemyShoot` fires suppressors first, at a shorter gap) while the flanker
  closes in. The flanker gets a **+20 pincer bonus** when a squadmate is
  alive, so the pair splits around you instead of charging in a line.
- **Hurt robots stop charging.** `hunt` now loses 30 points and `flank` 25
  points for 3 seconds after the robot is shot, so a hurt robot takes cover
  instead of walking into your next shot.
- **Morale recovery.** A brain whose `hurtT` is older than 8 seconds regains
  morale at 4 per second (`brainThink`, `regenT` clock) — a squad that has
  regrouped and calmed down comes back hunting at full confidence instead of
  staying cautious forever.
- **Guard patrols.** A guard whose patrol point is its current position picks
  a new patrol point within 4 cells of its home post (`randomOpenNear`) and
  walks there, so guards drift around their post instead of standing still.
- **Difficulty scaling — `aiScale()`.** Sight range, memory time, shot gap
  and robot health now scale with `state.wave`, `state.level` and the
  difficulty setting (wave 5 / level 5 on Hard sees ~8 cells and shoots
  ~35% faster than wave 1 on Easy; Easy robots stay at 1 hit).
- **Wanted as stars, lay-low cooling.** Wanted is shown as stars (★★★☆☆)
  in the HUD. Tagging a robot adds +10 alert, cracking its armour +4.
  Standing at the green hideout cools alert 3× faster than open ground.
- **Pickups, guns, vehicles, third person (same upgrade, GTA-3 feel).**
  `spawnPickups()` places 5 health boxes (+25), 3 ammo boxes (+8 shots) and
  2 gun boxes around the city; `checkPickups()` collects them, and
  `respawnPickups()` brings each one back 20 seconds after it is taken.
  Gun boxes unlock the two new weapons — Blaster Rifle (slot 6) and Rocket
  Blaster (slot 7) — which cannot be selected while locked
  (`switchWeapon` / `cycleWeapon` skip locked slots). Two driveable
  vehicles (gold ute + red ute NED-88); `nearestVehicle()` + `toggleVehicle()`
  with a 2.5-cell entry radius and a big ENTER VEHICLE / GET OUT button.
  Third-person only: the camera is always behind Ned and draws him in
  original code-art — iron helmet, armour breastplate, long coat, revolver
  (`drawNedThirdPerson`). There is no first-person mode left. The menu background is original
  code-drawn outback art (`drawOutbackBg`, `applyMenuBackground`) inspired
  by the Ned Kelly photo Joel sent — the background is original art inspired
  by the photo, **not the photo itself** (the photo is someone else's image
  and is never copied or embedded).

New test hooks (see `__nedKellyTest`): `hasLOS`, `aiScale`,
`nearestRealCover`, `respawnPickups`, `nearestVehicle`,
`drawNedThirdPerson`, `drawOutbackBg`.

## This is NOT the old AI

The v1.7.0 / v1.8.0 AI was a hard-coded **state machine**: patrol → chase → flee / cover,
with fixed distance thresholds (`if d < 6.5 chase`, `if hp <= 1 retreat`) and if/else
switches. Every robot ran the same switches, alone, with no memory and no teamwork.

**That design is gone. None of it is reused in v1.8.1.** The new engine is a
**utility brain**: every NPC has memory, a role, a squad, and a set of goals that it
scores every tick and picks the best of. Same game, same controls, same missions —
a different mind underneath, and it plays differently because of it.

## The new architecture

### 1. A brain per NPC — `newBrain(kind, role)`

Every robot, civilian and traffic buggy gets a brain:

```js
brain = {
  kind: "robot" | "civilian" | "traffic",
  role: "leader" | "flanker" | "distractor" | "driver" | "local",
  squad: 0,                                   // which squad it belongs to
  memory: {
    lastSeen: {x, y} | null,  lastSeenT: 0,   // where it last saw you, and when
    noise:    {x, y} | null,  noiseT: 0,      // where it last heard a shot
    hurtT: 0, helpedT: 0,                     // when it was hurt / helped
    fear: 0, trust: 50, morale: 100           // feelings as numbers, 0–100
  },
  goal: "guard", goalScore: 0, goalUntil: 0,  // what it chose, and how strongly
  lastGoal: ""
}
```

Memory **decays**: a sighting older than 5 seconds stops driving the hunt, a noise
older than 4 seconds stops driving the investigation. A brain that saw you a minute
ago does not know where you are now — it goes back to the *last place it saw you*,
not to your current position. That is the single biggest difference in how it feels:
you can break contact, and the robots genuinely lose you.

### 2. Utility scoring — `scoreGoals(t)` + `brainThink(t)`

Instead of `if (d < 6.5) chase`, each robot scores **ten goals** every tick and
picks the highest number. The goals, in plain words:

| Goal | What it means | Scores high when… |
|---|---|---|
| `hunt` | Chase the player | It saw you recently, you are close, morale is high |
| `flank` | Circle sideways while others charge | It saw you, it is a flanker, its squad has 2+ members |
| `distract` | Draw your fire, loud and close | It is a distractor, you are 3–7 cells away |
| `investigate` | Walk to where a shot was heard | A shot was heard recently, the noise spot is near |
| `guard` | Hold its post / patrol area | Nothing urgent is happening |
| `protect` | Defend the hideout | Story Missions 3–4 (rescue / defend) are active |
| `regroup` | Fall back to the hideout with its squad | Squad morale is under half, or 2+ squadmates are hurt |
| `retreat` | Run away from you | Its health is 1 hit left, or squad morale is very low |
| `surrender` | Hands up, stands still | Its health is 1 hit left **and** you are closer than 3 cells |
| `help` | (Robots: never — civilians use it) | — |

Two rules keep it from flip-flopping: a goal gets **stickiness** — if the current
goal is still within 12 points of the best, the brain keeps it for up to 1.5 seconds.
And `surrender` only fires once per encounter (it plays the surrender sound on the
change, not every tick).

`brainThink()` is the only decision point. `aiMoveEnemy()` just *acts out* whatever
goal the brain picked (`brainAct()`): hunt moves toward the last-seen position,
flank moves sideways + inwards, distract closes to 4 cells and stops, investigate
walks to the noise, regroup walks to the hideout, retreat runs away, surrender
stands still. Movement and thinking are separate — the old code mixed them.

### 3. Squad AI — `assignSquad()`, `shareKnowledge()`, `squadMorale()`

Robots are grouped into squads of 3 when they spawn. Roles rotate: leader, flanker,
distractor.

- **Shared knowledge:** when one robot sees you, `shareKnowledge()` writes your
  position into the squad's shared notebook, and every squadmate copies it if it is
  fresher than what they knew. A squad that has seen you *together* hunts together
  — they converge on your last known position, not each on a different guess.
- **Split roles:** the flanker circles while the leader/distractor charge. You will
  see one robot come straight at you while another slides around your side. That
  was impossible in the old design, where every robot did the same chase.
- **Group retreat:** `squadMorale()` is the squad's average health. If it drops
  below half, or two squadmates are down to 1 hit, the whole squad's `regroup`
  score jumps to 72 and they fall back to the hideout **together**. In the old
  design each robot fled alone, at its own threshold, and never came back as a group.
- **Morale damage:** every shot you fire near a robot drops its morale by 8; being
  hit drops it by 25. A squad you keep shooting at gets cautious before it gets dead.

### 4. Civilian AI — `civilianThink()`, memory + trust + fear

Civilians run the same brain shape, with different goals: `routine` (walk / stop /
talk), `flee`, `warn`, `help`.

- **They remember you.** Trust starts at 50. Shooting near a civilian drops trust
  by 12 and raises fear by 25. Rescuing the trapped civilian (Mission 3) raises
  every civilian's trust. Trust above 75 and you being downed makes a civilian
  pick `help` — it walks toward you.
- **Fear spreads.** A civilian whose fear passes 60 picks `warn`: every civilian
  within 3 cells gains 12 fear. One scared civilian can empty a street. In the old
  design civilians only fled when *they* were close to you.
- **They report you, but only when scared enough.** At wanted level 4+, a warning
  civilian raises your alert by 5 — the same as before, but now it is driven by
  that civilian's fear, not by a global flag.

### 5. Traffic + world AI — the same brain, not separate scripts

Traffic buggies score three goals the same way: `flee` (gunfire within 4 cells:
85), `yield` (you are within 2.5 cells: 72 — stop and honk), `route` (30 — keep
driving the loop). A buggy that hears gunfire *flees*; one that sees you *yields*.
Same scoring function shape, different goals.

The world director (`aiDirectorTick()`) is also a brain now: it scores the whole
city — wanted level, night bonus, mission — and from that decides spawns and a
world event. At wanted 4+ it can trigger a "squad sweep": a whole squad moving on
your last known position. Ambient events (buggy crash, civilian argument, dust
devil) still run on a timer, but the sweep is driven by world state.

## How it plays differently from the old AI

- **You can lose them.** Break line of sight for 5 seconds and the hunt score
  collapses — robots go back to investigating where they last saw you, then guard.
  In the old AI they chased you forever while you were within 6.5 cells.
- **They come at you in a pincer.** A flanker will appear on your side while the
  leader charges. Check the mini-map — the red dots split up now.
- **They give up as a group.** Hurt two members of a squad and the third will not
  keep charging alone; they regroup at the hideout and come back together.
- **Civilians have a history with you.** Shoot near them early and the whole
  street distrusts you; rescue the trapped one and they warm up.
- **Noise matters more.** Firing is not just a shot — it is a *sound* every nearby
  brain remembers for 4 seconds. Firing to test your gun will pull robots to
  where you fired from.

## What it is NOT

- Not a real AAA AI, not a neural network, not machine learning. It is ~300 lines
  of hand-written utility scoring in `fps-game.html` — numbers in a table, picked
  by hand, no learning, no pathfinding (robots walk in straight lines and slide
  around walls, they do not plan routes).
- Not Rockstar / GTA code, assets, maps or characters. GTA-style *behaviour* only:
  wanted levels, hiding to lose stars, traffic that yields, civilians that report
  you.
- No real people. Every NPC is a made-up robot. The HUD's "AI:" readout now shows
  the most common goal across all robots (Hunt / Flank / Guard / Regroup …), so
  you can see what the brains are thinking.

## Where the code lives

All of it is in `fps-game.html`, between the `AI ENGINE v1.8.1` markers:
`newBrain`, `assignSquad`, `squadOf`, `shareKnowledge`, `squadMorale`,
`squadDown`, `scoreGoals`, `brainThink`, `brainAct`, `aiDecide` (thin wrapper),
`aiMoveEnemy` (thin wrapper), `updateAI`, `spawnTraffic` / `moveTraffic`,
`spawnCivilian` / `civilianThink` / `moveCivilians`, `initAI`, `ensureAI`,
`aiDirectorTick`. Robots are created with a brain in `spawnRobot()`,
`spawnRobotAt()` and `spawnWave()`. Shots feed brains in `fire()` (noise + morale
+ civilian fear/trust); hits feed brains in `fire()` (`hurtT`, morale −25).
`enemyShoot()` only fires for goals hunt / flank / distract / guard / protect —
a surrendering, retreating or regrouping robot does not shoot.
