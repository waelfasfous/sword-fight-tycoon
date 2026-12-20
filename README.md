# Sword Fight Tycoon

A Roblox game: build your tower, earn cash, buy classic Roblox gear and fight the other players on the map.

![The tower and the map](images/front.jpg)

![A duel outside the shop](images/duel.jpg)

## What is in it

- A tycoon with several floors, droppers, upgraders and conveyor belts.
- A shop with more than 1,200 official Roblox gears.
- A skill tree, leaderboards, saved progress and a store.
- Keyboard, touch and controller support.
- Anti-cheat checks that run on the server, and admin tools for moderators.

## How it is built

About 22,000 lines of Luau, synced to Studio with Rojo.

**Tests that run without Studio.** One command builds the place, runs the real server scripts against a small stand-in for the Roblox API, plays through the economy, then tests leaving and rejoining, the store and the interface.

**Old gear in a new engine.** Many classic gears no longer work. A script loads each one in Studio, records which ones fail, and leaves those out of the shop.

## Status

In private testing on Roblox. The source is private, partly because the gear scripts belong to Roblox.
