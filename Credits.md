Orbweaver is a love letter to SillyTavern.

I still use SillyTavern all the time. It's where I learned what AI roleplay could be, and nearly everything here started as a question of what one of my favorite parts of it would look like one step further on. If you're happy in SillyTavern, stay there. It's brilliant, and its community built most of what this hobby stands on.

## Why I built it

I have twins. A roleplay session almost never ends where it started: I'd be mid-scene on my PC, get pulled away, and want to carry on from my phone without reloading, losing my place, or fighting the app. So Orbweaver keeps every device in step, live. A lot of the rest grew from wanting the hobby to fit around real life. Then I wanted my friends in the scene, then I wanted the story to keep score, and somewhere along the way a way to keep chatting from my phone turned into a multiplayer RPG engine. Scope creep is a hell of a drug.

## Built on ideas from

- **[SillyTavern](https://github.com/SillyTavern/SillyTavern)**: the character cards, presets, lorebooks, regex scripts, group chats and the whole way of thinking about a roleplay frontend. Orbweaver imports your SillyTavern library because it wouldn't exist without it.
- **[STMP (SillyTavern MultiPlayer)](https://github.com/RossAscends/STMP) by RossAscends**: several humans in one SillyTavern scene. Orbweaver's shared rooms, multiple humans and multiple characters in one live scene, started from wanting that in every room.
- **[Guided Generations](https://github.com/Samueras/GuidedGenerations-Extension) by Samueras**, which began as a [Quick Reply set](https://github.com/Samueras/Guided-Generations). Orbweaver's guided replies, corrections and steering come straight from it: typing a steer before you ask for a reply, rewriting a reply with a specific fix, drafting your own line.
- **[Moonlit Echoes](https://github.com/RivelleDays/SillyTavern-MoonlitEchoesTheme) by RivelleDays**: the Echo, Whisper, Hush, Ripple and Tide message styles. Orbweaver's chat styles are SillyTavern's Flat, Bubble and Document plus those five, rebuilt for its own theme engine.
- **[RPG Companion](https://github.com/SpicyMarinara/rpg-companion-sillytavern) by Marinara**: tracked stats, quests, inventory and scene state in a panel beside the story. Orbweaver's game mode is directly inspired by it.
- **[Marinara Engine](https://github.com/Pasta-Devs/Marinara-Engine) by Marinara and the Pasta-Devs team**: a fellow open-source roleplay frontend I studied closely while building this. Several of Orbweaver's ideas, like reactions characters can join in on, smarter speaker targeting and parts of the image pipeline, started from seeing how Marinara Engine approached them.

## From my own extensions

The Refinery grew out of two SillyTavern extensions I wrote first, [CharacterTools](https://github.com/Inktomi93/SillyTavern-CharacterTools) and [CardRefinery](https://github.com/Inktomi93/SillyTavern-CardRefinery). If you used either one, thank you. CardRefinery's pitch was "Your Waifu Is Trash. Let's Fix That." Orbweaver started from fixing the card and grew into the whole table, and the Refinery is the part that still fixes the card. → [[Refinery]]

The persona pin started as [PersonaPin](https://github.com/Inktomi93/SillyTavern-PersonaPin), a small extension that locked a card's `{{user}}` to the persona that opened the chat. Orbweaver does the same, built in. → [[Characters and personas|Characters-and-Personas]]

## What ships with it

Orbweaver ships nine example plugins: Affinity Tracker, Card Atlas, Draft Polish, Keepsake Camera, Oracle Deck, Pocket Arcade, Research Familiar, Scene Chips and Story Clocks. → [[Plugins]]

Plugin authors start from one of two template repositories: [OrbWeaver-plugin-template](https://github.com/Inktomi93/OrbWeaver-plugin-template) for plugins that work behind the scenes, and [OrbWeaver-plugin-template-scripted-ui](https://github.com/Inktomi93/OrbWeaver-plugin-template-scripted-ui) for plugins with their own visuals.

The repository has no separate NOTICE or attribution file. The code is under the GNU Affero General Public License in `LICENSE`, and the acknowledgements are on this page.

## The familiar's art

The pets use the [Cozy Pixel Animals](https://riclmbr.itch.io/cozy-pixel-animals-200-animated-cute-animal-sprites) pack, and the pixel frames, patterns, emotes, loaders and display font use the [Cozy Pixel UI](https://riclmbr.itch.io/cozy-pixel-ui-4261-sprites-12-themes-9-slice-panels-buttons-hud-icons-portraits) kit, both by Riclmbr and both released under [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Credit is appreciated, so here it is.

The cocoon was generated with Google's Gemini for this project. Its animation frames are scripted from that output, and its colours are locked to the Cozy Pixel palette. It is not part of the Cozy Pixel kit.

The placeholder pet is original vector art drawn for this project with Claude.

Drawing your own familiar is a TypeScript port of the method in OpenAI's [hatch-pet skill](https://github.com/openai/skills/tree/main/skills/.curated/hatch-pet), licensed under the Apache License 2.0. Every picture it makes is drawn by your own image model on your own connection and belongs to you.

## Thank you

To everyone who writes cards, presets, lorebooks and extensions and shares them for free: this hobby runs on you.
