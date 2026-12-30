# Saltgrass Island

A small 3D island you can walk around in the browser, together with whoever else has the page open. One HTML file, no build step, no server.

**Play:** https://tomer-ba-text.github.io/saltgrass-island/

## Controls

| Key | Action |
|---|---|
| W A S D or arrow keys | Walk |
| Mouse | Look |
| Shift | Run |
| Space | Jump |
| T | Skip ahead a couple of hours, for everyone |
| M | Sound on or off |
| Esc | Free the mouse |

## Walking together

Everyone who opens the link lands on the same island. Type a name on the start card, or keep the one you are given.

- Other walkers show up with their name over their head and a dot on the compass in the colour of their coat.
- The time of day is shared. At night everyone carries a lantern, so you can find each other in the dark.
- For an island of your own, add `#` and any word to the link, for example `https://tomer-ba-text.github.io/saltgrass-island/#friday`. Only people who open that exact link meet there.
- An island holds 16 walkers. Anyone past that is moved to a second island on their own.

### How it works

Browsers connect straight to each other with [Trystero](https://github.com/dmotz/trystero). There is no game server and no account. Public relays are used only to introduce two browsers to each other, after that the data goes directly between them.

Two things follow from that:

- Some networks block direct connections (strict office or mobile networks, mostly). A visitor behind one can still walk the island, but will not see anyone else.
- Because the connection is direct, another walker's browser can technically see your IP address, the same as in any peer-to-peer app.

## What is in it

An island about 450 m across with hills, forest, tall grass and a calm sea. Four places to find: a lighthouse, standing stones, a cabin by a small lake and a beached boat. A day and night cycle runs while you walk.

Everything is generated in code when the page loads, from a fixed seed, so every visitor gets the same island. It uses [three.js](https://threejs.org) and [Trystero](https://github.com/dmotz/trystero) from a CDN and nothing else.
