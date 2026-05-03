# ⏳ Neon Pendulum Wave

*Multiple pendulums with slightly different lengths swing together, creating mesmerizing wave interference patterns. Adjust pendulum count, gravity, length spread, trail fade, color cycling. Click to pause/resume. Watch Newton's clockwork glow.*

---

## What is this?

A pendulum wave demonstration: a series of pendulums with gradually increasing lengths are set swinging together. Because the period of a pendulum depends on its length (`T = 2π√(L/g)`), each pendulum swings at a slightly different frequency. Over time, they drift in and out of phase, creating beautiful wave patterns, clusters, and chaotic-looking motion that eventually re-synchronizes. It's a classic physics demo, neon-ified with glowing trails and color cycling.

---

## Features

- **15–40 pendulums** (adjustable) with lengths spread across a range
- **Real-time physics** using the small-angle approximation (simple harmonic motion)
- **Neon glow effects** on pendulum bobs and arms
- **Trail fade** to visualize motion paths
- **Global color cycling** — hue shifts over time
- **Adjustable parameters:**
  - Pendulum count (3–40)
  - Gravity (0.2–2) — changes all periods simultaneously
  - Length spread (0.1–1.5) — controls how much lengths differ; higher = more dramatic wave patterns
  - Trail fade (0.005–0.2) — persistence of trails; lower = longer trails
  - Color cycle speed (0–2)
- **Pause/resume** by clicking anywhere
- **Randomize** — pick random settings for new configurations
- **Period readout** — shows exact period (seconds) of the middle pendulum
- **Stats overlay** — FPS counter
- **Single HTML file** — no dependencies

---

## How to Use

1. Open `index.html`
2. Watch the pendulums swing together, their bobs tracing looping patterns
3. **Click** the canvas to pause/resume
4. Use sliders to change behavior:
   - **Pendulum Count** — more pendulums give denser wave patterns, but slower initial sync
   - **Gravity** — higher gravity = faster swings, shorter periods
   - **Length Spread** — how varied the lengths are; low spread = almost identical periods (less interesting), high spread = very different periods (more chaotic patterns)
   - **Trail Fade** — lower = trails persist longer, creating dense flowing ribbons; higher = sharper motion blur
   - **Color Cycle** — rate at which overall hue rotates
5. Press **Randomize** to generate a new random configuration
6. Watch for moments when all pendulums align (they all swing together) — these are the "reset" points before they drift apart again

---

## Technical Details

- Each pendulum obeys: θ(t) = θ₀ cos(ω t + φ), where ω = √(g/L). Initial phase φ is set so all pendulums start at θ₀ = 90° (released from horizontal) at t = 0.
- Positions: x = center + L sin(θ), y = L cos(θ). Pivot at top center of screen.
- Lengths distributed exponentially (since T ∝ √L) to make periods evenly spaced. We map index → length factor uniformly, then compute ω from that.
- Rendering: arms drawn as faint lines; bobs drawn as glowing circles with `shadowBlur`. Background faded each frame with semi-transparent black to create trails.
- Performance: O(N) per frame; N ≤ 40 trivial.

---

## The Real Story

Pendulum waves are a classic demonstration of beat frequencies and phase relationships. With carefully chosen lengths, the system cycles through states where pendulums line up in a wave, form clusters, and eventually re-synchronize. The effect is both soothing and hypnotically mathematical. Adding neon trails turns each bob into a glowing paintbrush, and the accumulated trails form intricate lace-like patterns. It's like watching a silent, luminous choreography dictated by the square root function.

---

*Made with ⏳ and square roots.*

**Repo:** https://github.com/Kiloooai/neon-pendulum-wave
