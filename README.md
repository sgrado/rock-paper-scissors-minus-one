# Rock Paper Scissors Minus One

**Computer vision · Python · MediaPipe · Game theory**

Each player shows two hands, then withdraws one. Given a single overhead photo of all four hands, which hand should our player keep?

I integrated the team’s gesture recognition and strategy components, collected 30 photos and evaluated the recommendations in simulation. The interface keeps the recommendation hidden until the player reveals it.

## From photo to decision

```mermaid
flowchart TD
  A["Overhead photo"] --> B["Locate hands and identify gestures"]
  B --> C["Our two gestures"]
  B --> D["Opponent's two gestures"]
  C --> E["Compute probabilities for each hand"]
  D --> E
  E --> F["Sample a hand and reveal the choice"]
```

## Why the same photo can produce different answers

Suppose we show **paper and scissors** against **paper and rock**. Paper can win or tie, so it looks like the obvious choice. But if we always keep paper, the opponent can always force a tie by keeping paper too. Occasionally keeping scissors makes that response risky.

I checked whether the program randomized its choices as intended for this matchup.

| Hand kept | Theoretical probability | Observed in 10,000 draws |
| --- | ---: | ---: |
| Paper | 66.7% | 66.1% |
| Scissors | 33.3% | 33.9% |

The observed paper rate was **0.6 percentage points** below the target. This experiment isolates the strategy sampler by supplying the gestures directly. Camera recognition needs its own evaluation.

## Can the strategy exploit predictable play?

In a 5,000-round simulation against a predictable opponent that favoured a particular move, the adaptive strategy averaged **+0.538** payoff per round, compared with **−0.001** for the fixed equilibrium strategy. Against an equilibrium opponent, both averaged close to zero. The benefit depended on having a pattern to learn.

*Team project · Western University · AISE 3350A*

---

[More projects by Sofia Grado](https://github.com/sgrado)
