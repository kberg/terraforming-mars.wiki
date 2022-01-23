## Pathfinders

The Pathfinders fan expansion was developed in this repository, and some development notes and details are still  here:

But keep a few things in mind:

* This implementation includes
  * 66 of the 76 project cards
  * 13 of the 16 preludes
  * 10 of the 23 Corporation cards
  * All the Global events.

 See below for the project cards not yet included.

* [This is the implementation being used](https://www.dropbox.com/s/9clquiozumkassy/Terraforming%20Mars%20Pathfinders%20Duststorm%20Edition%20ENG.rar?dl=0). The Moon track comes from (TODO)

## Status

![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) `Unlieky`
![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) `#c5f015`
![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) `
### Project cards:

10 project cards unimplemented:

* [PROBABLY] Communication Center: This is doable, but it has a tricky behavior.
* [PROBABLY] Botanical Experience: This is doable, but pretty tricky. It has some "automatic behavior" that is hard to get right, as I'm seeing already with another Pathfinders card with automatic behavior.
* [PROBABLY] Charity Donation: Just a matter of time.
* [PROBABLY] Oumuamua Type Object Survey: Just a weird card, you know?
* [MAYBE] Think Tank: Introduces complicated requirements rules.
* [MAYBE] Curiosity Labs: Making the app support one care with two resource types is nearly impossible. (MAYBE I can do it with a proxy card.)
* [MAYBE] Crashlanding: Has particularly complicated adjacency rules.
* [UNLIKELY] Martian Transhipment Station: Has a particularly complicated effect.
* [UNLIKELY] Specialized Settlement: Hard to make compatible with Robotic Workforce
* [UNLIKELY] Gateway Station: Wow, a board space outside the map grid? Don't expect it. I mean, it's doable, but I'm not putting that kind of stress on the rest of the game.

### Corp cards:

* [PROBABLY] BioSol: Just a matter of time.
* [PROBABLY] MindSetMars
* [MAYBE] MarsMaths: Nothing here is terribly complicated, but it's also not so simple.
* [MAYBE] SolBank: Spending resources like this isn't that easily centralized.
* [MAYBE] Aurorai: Soylent Seedling Systems made it possible for a customized resource discounting standard projects.
* [MAYBE] OdysseyEffect: Cool card. Not sure how the viz will work.
* [MAYBE] MarsFrontierAlliance: Card viz might be tricky, but it's doable.
* [UNLIKELY] Planet PR: Looks neat, but tricky, and also a weak card.
* [UNLIKELY] Sistemas Seebeck: Having this card work as both heat and energy seems not possible
* [UNLIKELY] Spire: This is a visualization nightmare.
* [UNLIKELY] GagarinMobileBase: I wish this was easy to add. I love the idea of it driving a vehicle across the surface.
* [UNLIKELY] HabitatMartae: This turns out to be really really tricky. The card is worded different from how wild tags work.
* [MAYBE] Adhai High Orbit Construction: A lot of work.

### Preludes
* [MAYBE] Survey Mission: It would be a lot of viz work, probably a bit complicated, to be honest. But maybe doable.
* [MAYBE] Consolidation: I love the idea of this card, but it'll be tricky.
* [MAYBE] The New Space Race: Everything here seems doable, including the first generation ruling party. But, hrm, I'm not so sure.

## Bugs:

* Martian Culture does not trigger third communication center.
* Communication Center an some event condition breaks the game. I don't know what to do.

FR:
* Consider replacing Lunar Embassy's tags so it includes a Moon tag (replace the Earth tag?)
