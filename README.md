# ECAL Pinball

**A fast, neon-lit pinball table that runs right in your browser — no install, no plugins, no waiting.**

ECAL Pinball is a 2D arcade pinball game with snappy flippers, glowing bumpers, and a striking red-on-black look inspired by Swiss design school posters. It plays beautifully with a keyboard on desktop and with touch on your phone or tablet — and when you're done playing the table we built, you can open the built-in editor and reshape it into your own.

🎮 **Play it here:** [https://github.com/MushroomFleet/ecal-pinball-demo](https://github.com/MushroomFleet/ecal-pinball-demo)

---

## ✨ What you can do

### Play pinball
Launch the ball, keep it alive with the flippers, and rack up points off three glowing bumpers — each one flashes and pops a score bonus when you hit it. The ball moves the way you'd hope it would: a fast-moving flipper sends it flying, a lazy one barely nudges it. You get **three balls per game**; drain the last one and your final score goes up in lights.

### Watch the attract mode
Leave the title screen alone for a moment and the machine plays itself — launching balls and flicking the flippers like an arcade cabinet waiting for a player. Press **Space** (or just tap) to take over.

### Redesign the table
Pause the game and open the **Geometry Editor**. From there you can:

- **Drag** any wall, bumper, gate, or flipper to a new position
- **Add** new walls, bumpers, and one-way gates with a click
- **Delete** anything you don't want (the flippers are protected — every table needs them)

Your changes are live: exit the editor and play your new layout immediately.

### Share your creations
Any table you build can be **exported as a small JSON file** and shared with friends — and any table someone sends you can be **imported** straight back in from the pause menu. Build a brutal trap table, send it to a friend, see if they survive it.

---

## 🕹️ Controls

| Action | Desktop | Touch |
|---|---|---|
| Left flipper | `←` or `A` | Hold the bottom-left of the screen |
| Right flipper | `→` or `D` | Hold the bottom-right of the screen |
| Launch ball / start | `Space` | Tap |
| Pause / menu | `Escape` | — |

Both flippers work at the same time on touch screens, so trapping and passing the ball works just like on a real machine.

---

## 📱 Plays anywhere

- **Any screen size** — the table scales to fit your window or phone, always keeping its proportions
- **Desktop and mobile** — full keyboard support plus dedicated touch zones
- **Fully self-contained** — everything loads from the page itself; nothing is fetched from third-party servers
- **Motion-sensitive friendly** — blinking UI effects switch off automatically if your device requests reduced motion

---

## 🎨 The look

ECAL Pinball wears a bold, poster-like visual identity: a deep black playfield, a single electric red accent, chunky display lettering, fine hairline geometry, and a subtle scanline shimmer over everything — equal parts arcade cabinet and design-school print room.

---

## 🤖 How it was made

This game is a demonstration of AI-assisted game creation. The table's look and feel were shaped in **Claude Design** together with a **custom frontend design skill**, and the gameplay itself was built from the **Pinball-TINS plan** — a "There Is No Source" style document that describes the entire game in plain language, which the AI then turned into a working, playable machine. What you're playing is the finished result of that process.

---

## 📚 Citation

### Academic Citation

If you use this project in your research or work, please cite:

```bibtex
@software{ecal_pinball_demo,
  title = {ECAL Pinball: a browser-based 2D pinball game with a built-in table editor},
  author = {Drift Johnson},
  year = {2026},
  url = {https://github.com/MushroomFleet/ecal-pinball-demo},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
