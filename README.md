# Turbo Lane Racer

A complete, playable top-down arcade racing game in a single HTML file. No dependencies, no build step — just open `index.html` in any browser (double-click it, or serve the folder with any static server) and play.

## How to Play

Dodge the traffic for as long as you can. Your speed and the traffic density keep rising, so the longer you survive, the harder it gets.

**Scoring**
- Distance: points accumulate the faster and further you drive
- **+50** for every car you overtake
- **+25** for every near miss (passing a car with inches to spare)
- One crash ends the run — your best score is saved

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer left / right | Arrow Left / Arrow Right or A / D | On-screen ◀ ▶ buttons |
| Accelerate | Arrow Up or W | ▲ button |
| Brake | Arrow Down or S | ▼ button |
| Start / Restart | Enter, Space, or R | Tap the screen |

## Features

- Start screen with countdown, game-over screen with score / distance / time, instant restart
- Speedometer (km/h), score, distance, timer and best-score HUD
- Progressive difficulty: top speed and traffic density ramp up over ~75 seconds
- Collision detection, near-miss and overtake bonuses, crash particles and screen shake
- Smooth `requestAnimationFrame` rendering with scrolling road markings, kerbs and roadside scenery for a real sense of speed
- Works on desktop and mobile (touch buttons appear on touch devices)

Good luck — how long can you last?
