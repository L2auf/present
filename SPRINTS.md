# Agile roadmap and sprint definitions

The delivery principle is that each sprint ends in a demonstrable, usable increment. A sprint must not depend on a later sprint to be presentable.

## Sprint 1 — Christmas gift website (included in this repository)

**Goal:** a personal, deployable gift experience.

**Scope:** hero, acceptance letter, 19 sequential balloons, four houses, heads of house, 20 greetings, music selector, BryceAI shell + server endpoint, responsive styling, deployment instructions.

**Demo:** open the public site, open the letter, pop all 19 balloons, reveal greetings, try the playlist, and ask BryceAI a question.

**Definition of done:** the Sprint 1 checklist in the README passes; production build works; deployed site is reachable; no API keys or unlicensed media are committed.

## Sprint 2 — Magical interactions

**Goal:** add replayable mini-interactions without turning the project into a difficult game.

Candidate features: spellbook with 4–6 beginner spells, click-to-cast practice, Alohomora secret lock, simple house points, collectible stars, small sound and motion effects, optional name personalization. Prioritize one cohesive mini-game over many unfinished mechanics.

**Demo:** a short spellcasting activity that can be completed in under two minutes and replayed.

## Sprint 3 — 2D Quidditch

**Goal:** a fun single-player browser game with low-friction controls.

Start with a top-down or side-view 2D pitch, a player broom, one opponent or obstacle pattern, goal rings, a simple score, a short timer, and a Snitch bonus. Use Canvas or a lightweight 2D game framework. Include keyboard and touch controls.

**Demo:** one complete match with start, play, score, win/lose state, and restart.

## Sprint 4 — 3D Quidditch comparison

**Goal:** a smaller 3D interpretation, not a photorealistic commercial game.

Use Three.js or a browser 3D framework. Begin with one small pitch, low-poly environment, camera follow, broom movement, one goal, and a Snitch. Compare steering, spatial awareness, performance, and accessibility with the 2D build.

**Demo:** one 3D practice course with a start and finish state.

## Sprint 5 — Magical duels

**Goal:** one approachable spell arena.

Use original fan-game staging rather than recreating film footage or exact scenes. Start with two opposing wizards, three spells, simple cooldowns, dodge/block, health bars, and an easy mode. A duel can be inspired by the idea of a dramatic wizard face-off without copying dialogue, shots, or soundtrack.

**Demo:** one short duel that can be won and replayed.

## Sprint 6 — Polish and QA

**Goal:** reliable, accessible presentation.

Test current browsers, narrow mobile screens, reduced-motion settings, keyboard navigation, audio failure, API failure, slow network, missing environment variables, and deployment logs. Tune copy, responsive layouts, loading and error states.

**Demo:** a release candidate with a visible test checklist and resolved critical bugs.

## Sprint 7 — Multiplayer prototype

**Goal:** test multiplayer only after single-player controls are stable.

Start with a private two-player room, ready state, synchronized movement, simple score, disconnect handling, and rematch. Consider a hosted WebSocket service or a small Node service. Do not start with public matchmaking, accounts, chat moderation, rankings, and multiple maps all at once.

**Demo:** two players join the same private match and complete one short round.

## Backlog ideas (not commitments)

- Additional maps and visual themes.
- A Forbidden Journey-inspired flight sequence using original art and level design.
- House selection and cosmetic broom customization.
- A scene-inspired duel mode with original dialogue and music.
- Save progress, optional guest profiles, and a private shareable results card.
- Additional playlist entries and user-supplied audio.

## Prioritization rule

At sprint planning, choose one primary feature and at most two small supporting items. Move everything else to the backlog. Demo the working build at the end of every sprint before starting the next one.
