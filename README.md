# Slicebreak

A roguelite brick-breaker where the only thing that matters is how you slice.

**Play it:** https://kindly.github.io/slicebreak/

## How it plays

- The ball bounces off the bat like a mirror. Where it lands on the bat doesn't matter.
- Swipe the bat sideways as the ball lands to slice it. The bounce tilts away from your swipe, and a faster swipe tilts it more.
- A fast enough swipe is a **hard slice**, which triggers many of the abilities.
- Each level has a hit limit and a time limit. Running out of either costs a life and restarts the level.
- After each level you pick one of three abilities. No ability changes how slicing works, so the skill you learn carries through the whole run.
- Clearing depth 4 gives you the first level of Lift for free, on top of your normal pick, so you can smash the ball at the first boss.
- If you don't like any of the abilities on offer, you can skip for points.
- Targets come in different shapes, rare at first and common later: bricks, circles, diamonds, triangles and tilted bars. The ball bounces off the real surface, so round and angled targets send it off in new directions.
- Depths 3, 8, 13 and so on are **colour match** levels. Depth 3 is an easy introduction: 4 targets, one colour on each side. The ball only breaks targets of its own colour. You choose the colour: hold your bat against the left or right side for a moment to paint it, and the ball takes that colour when you hit it. From depth 13 the top left corner (go up with Lift) is a third colour, and from depth 38 the top right is a fourth. Cannon bolts take the ball's colour, and bolts, zaps and explosions only break matching targets too.
- Depths 12, 17, 22 and so on are **speed test** levels. Blocks marked + only break to a fast ball and blocks marked − only to a slow ball, so you use Lift to change speed. The ball turns the colour it can break, and a gauge shows its speed.
- Every 5th level is a boss. The faster the ball hits it, the more damage it does, and each boss needs a faster ball than the last. At normal speed, later bosses take less. Bolts, zaps and explosions also get weaker with each boss. Its purple shots each take a chunk off the bat, and enough of them shoot the bat away completely; it grows back a step at a time. From the second boss on, some shots are icy and freeze the bat for a moment.
- From depth 16 some targets move. From depth 26 some have steel doors that open and close, and you can only damage them while they're open. Hit and time limits also tighten from depth 20.
- **Depth 40 is a duel against the bot.** It guards the top, you guard the bottom, and the first to 7 points wins. There's no time limit, and losing the match costs a life. It aims for shots that come straight back to it if you don't slice them. Hit the ball near it and it smashes; stretch it wide and it can only float the ball back. You have 15 shots to win each point (the number on your bat): if the bot returns the last one, the point is its. Its bat shrinks as a rally goes on, yours never does. The bot has 10 levels (shown on its bat): it starts at 6, goes up quickly as you pull ahead and comes down again when it catches up. It also gets stronger with your abilities, but every ability does something here (cards say what from depth 20). Win and the run is won, with the option to carry on in endless mode.
  - Razor Edge: the bot can't smash back your hard slices. Ember: hard slices shrink the bot. Overdrive: hard slices stun it.
  - Clean Cut: hard slices don't use up a shot. Stamina: +1 shot per point. Clock and Time Cut: the bot reacts later.
  - Static: a chance to stun the bot when it hits the ball. Bat Cannon: bolts shrink it. Cross Shot: it misjudges wide shots more.
  - Safety Net saves one ball per level per match. Lift, Big Ball and Long Bat work as usual.
- You start with 2 lives. Beating a boss refills them.
- The reward after a boss is better: Second Wind (a permanent extra life, only offered here) plus two abilities that each jump two levels.

## Controls

| | Mouse | Touch | Keyboard |
|---|---|---|---|
| Move bat | move the mouse | drag anywhere | A/D or ←/→ (Shift = faster) |
| Serve | click | lift your finger | Space |
| Move bat up/down (Lift ability) | move the mouse | drag up/down | W/S or ↑/↓ |
| Pause | click the top bar, P or Esc | tap the top bar | P or Esc |

With a mouse or trackpad, clicking into the game captures the pointer, so it can't drift off the field and the bat stops at the edges of where it can go. The capture stays on for the ability and game-over screens, which show their own cursor. Press Esc (or switch windows) to get the real cursor back; the game pauses.

## Testing a level

Add a fragment to the URL to start further in. Changing it takes you back to the title screen, so there's no need to reload.

- `#level=12` starts at depth 12, with Lift 1 (you'd always have it by then)
- `#level=20&random` also gives you random abilities, as if you'd played that far
- `#level=17&lift=3&cannon=2&lives=9` sets abilities and lives yourself

- `#level=40&random&bot` lets a bot play, with human-like reactions and mistakes (`bot=perfect` removes the limits)
- `#level=40&random&rival=5` sets the bot's starting level in the final duel, from 1 to 10 (normal runs start at 6)

Ability names: `razor`, `ember`, `over`, `clean`, `tcut`, `lift`, `big`, `wide`, `stam`, `clock`, `net`, `chain`, `cannon`, `cross`, `heart`. Test runs don't count towards your best score.

## Running it

It's a single `index.html` with no dependencies. Open it in a browser.

## Tuning

The constants at the top of the script set how slicing feels (`HARD`, `MAXS`, `CUT`, `MAX_ANGLE`). The difficulty ramp is in `startLevel`: `f` sets hits per brick and `g` scales the seconds allowed per hit.
