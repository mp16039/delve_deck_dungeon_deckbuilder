# Delve & Deck

A dark fantasy dungeon deckbuilder that runs in a single HTML file. Build a deck, explore a 5×5 dungeon one room at a time, and defeat the boss on each of three floors. Play alone or pass and play with up to four people on one screen.

![Five premium cards from the game](screenshots/cards.png)

## Playing

Download `delve_deck_dungeon_deckbuilder.html` and open it in any modern browser. Nothing needs to be installed.

The page loads Tailwind CSS, Tone.js and two Google Fonts from the internet, so it needs a connection the first time it opens.

![Setup screen with party size and class selection](screenshots/setup.png)

## How a turn works

1. You draw five cards and get one free Step.
2. Click cards in your hand to play them. They give Gold, Power, Steps and Block.
3. Spend Steps to move into a neighbouring room. Unseen rooms flip over when you enter.
4. Spend Power to hit the enemy in your room. Ranged Power can also hit a revealed enemy next to you.
5. Spend Gold in the Dungeon Store. Bought cards go to your discard pile and come back in later hands. You can also pay 3 Gold to draw a card.
6. Click **End Turn**. If an enemy is still alive in your room, it flips a card from its attack deck and strikes.

The boss always hides in the bottom two rows. Defeating it shuffles a Treasure card into every hero's deck and opens the stairs to the next floor. Clearing the third floor wins the game, and you can keep going into endless floors after that.

![A turn in progress with a combo ready to fire](screenshots/gameplay.png)

## Classes

| Class | HP | Symbol | Plays like |
|---|---|---|---|
| Knight | 24 | Shield | Heavy Block, and leftover Block protects allies in the same room |
| Rogue | 18 | Dagger | Extra Steps, card draw and Gold, plus trashing weak cards |
| Cleric | 20 | Sun | Healing and reviving allies within one room, and purging Wounds |
| Mage | 16 | Star | High Power, Ranged attacks and draw engines |

## Combos

Every class card carries a symbol. Many cards have a **Combo** that fires when another card with the same symbol is in play this turn, or a **Mastery** that needs two. Combos also fire after the fact, so playing the matching card second still counts. A card whose combo is ready glows gold in your hand.

Boss Treasures carry the Wild symbol, which matches every class.

## The cards

Every card and icon is drawn in the game itself with SVG, so there are no image files or emoji to load and everything shares one style.

* **Foil frames.** Each class has its own metal. Knights are steel, Rogues are verdigris, Clerics are gold, Mages are amethyst, and gear is bronze. Treasures use a rainbow holographic frame.
* **Card art.** Every one of the 28 cards has its own illustration.
* **Icons.** Rules text uses icons for Gold, Power, Block, Steps, Draw, Heal and Ranged, so a card can be read at a glance.
* **Rarity.** A gem on the type line shows Starter, Uncommon, Rare, Epic or Legendary. Epic and Legendary cards have a foil sheen.
* **Collector numbers.** Each card is numbered in the set, from DLV 001 to DLV 028.
* **Tilt and glare.** Cards lean towards the pointer and catch the light as you move over them.

The Dungeon Store shows five cards side by side. Hover over one to enlarge it.

![Hovering a card in the Dungeon Store](screenshots/store-hover.png)

The **Card Codex** button on the title screen and in the game shows the full set.

![The Card Codex showing every card](screenshots/codex.png)

## Combat

Revealed enemies show their health and attack in the room. The panel on the right shows the selected room, and when an enemy attacks, the card it flipped appears below.

![Fighting a Shadow Stalker](screenshots/combat.png)

## Rooms

| Room | Effect |
|---|---|
| Creature | Fight it for a Gold bounty |
| Boss | Bottom two rows. Drops a Treasure for every hero |
| Trap | Evade with 1 Step, brace with 3 Block, or take the damage |
| Healing Fountain | Restore 5 HP |
| Ancient Forge | Trash one card |
| Scrying Pool | Reveal the rooms around you |
| Hidden Cache | Gain 3 Gold |
| Mystic Altar | Take one Store card for free |
| Safe Passage | End your turn here to heal 2 HP |

## Recent fixes

* When two effects asked for a choice at once, such as a Torch and a combo that trashes a card, the second choice replaced the first and its effect was lost. Choices now wait in turn.
* A trap revealed early by the Scrying Pool never went off when you walked into it. It now springs as normal.
* Player names containing quotes or angle brackets broke the setup screen. Names are now escaped.

## License

No license has been chosen yet.
