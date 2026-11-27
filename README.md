# Crossed Wires

**A playful phone game about working across cultures.**
Play it at **https://crossed-wires.croftware.com**

![Crossed Wires](og-image.png)

You've joined Havblik, a company on the harbour in Aarhus where colleagues from a dozen countries share one office floor. Read the room, pick your reply, and keep both trust and delivery high, without crossing wires.

## How it plays

1. **Choose the company:** software, product design, toy design, science (drug discovery) or engineering (wind turbines). The people stay the same; the work, vocabulary and stakes change.
2. **Map your own culture:** pick from 16 home cultures and fine-tune eight sliders. A radar chart compares you with Denmark.
3. **Choose a role:** team lead, team member or new arrival. Each has eight scenes, one for each scale.

Each scene shows **your culture gap** with that colleague before you answer. After you answer you get:

- the outcome, and the best move if you missed it
- a scale showing **You**, your colleague's culture and Denmark
- a short insight and a practical tip
- **Mirror mode:** replay the moment as your colleague and read their thoughts on hearing a clumsy reply

## Extras

- **Daily Havblik:** one scene a day with a shareable result
- **Share grid:** copy your 🟩🟨🟥 result, culture and biggest gap to Denmark
- **Workshop mode:** one shared screen; the team votes, locks in an answer, then discusses a prompt for that scale
- **Installable:** add it to your home screen; it works offline after the first visit

## The eight scales

Communicating · Evaluating · Persuading · Leading · Deciding · Trusting · Disagreeing · Scheduling

The scales are inspired by Erin Meyer's *The Culture Map*. Country positions are the author's own approximations: they describe broad tendencies, and individual people vary. Crossed Wires is an independent work. It is not affiliated with or endorsed by Erin Meyer or her publisher.

## Screenshots

| | | |
|---|---|---|
| ![Intro](screenshots/1-intro.png) | ![Culture map](screenshots/2-culture.png) | ![Scene](screenshots/3-scene.png) |
| ![Reveal](screenshots/4-reveal.png) | ![Mirror mode](screenshots/5-mirror.png) | ![Results](screenshots/6-results.png) |

## Technical notes

- A single static `index.html` with no build step, framework or tracking
- Fonts (Fredoka, Nunito) are self-hosted, so no requests go to Google
- Progress, best scores and your culture profile stay in your own browser (`localStorage`)
- `sw.js` caches the game for offline play. Bump `VERSION` in `sw.js` on each deploy.

## Credits

Design, writing and code: Nathan Brown · [Croftware](https://www.croftware.com) · nathan@croftware.com

© 2026 Nathan Brown (Croftware). All rights reserved. Free to play. See [LICENSE](LICENSE).
