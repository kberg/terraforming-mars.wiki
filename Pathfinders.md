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

![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) `Unlikely`
![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+) `Maybe`
![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) `Probably`
### Project cards:

10 project cards unimplemented:

* ![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) Communication Center: This is doable, but it has a tricky behavior.
* ![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) Botanical Experience: This is doable, but pretty tricky. It has some "automatic behavior" that is hard to get right, as I'm seeing already with another Pathfinders card with automatic behavior.
* ![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) Charity Donation: Just a matter of time.
* ![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) Oumuamua Type Object Survey: Just a weird card, you know?
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  Think Tank: Introduces complicated requirements rules.
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  Curiosity Labs: Making the app support one care with two resource types is nearly impossible. (MAYBE I can do it with a proxy card.)
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  Crashlanding: Has particularly complicated adjacency rules.
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Martian Transhipment Station: Has a particularly complicated effect.
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Specialized Settlement: Hard to make compatible with Robotic Workforce
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Gateway Station: Wow, a board space outside the map grid? Don't expect it. I mean, it's doable, but I'm not putting that kind of stress on the rest of the game.

### Corp cards:

* ![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) BioSol: Just a matter of time.
* ![#1589F0](https://via.placeholder.com/15/1589F0/000000?text=+) Mind Set Mars
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  MarsMaths: Nothing here is terribly complicated, but it's also not so simple.
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  SolBank: Spending resources like this isn't that easily centralized.
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  Aurorai: Soylent Seedling Systems made it possible for a customized resource discounting standard projects.
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  OdysseyEffect: Cool card. Not sure how the viz will work.
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  MarsFrontierAlliance: Card viz might be tricky, but it's doable.
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Planet PR: Looks neat, but tricky, and also a weak card.
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Sistemas Seebeck: Having this card work as both heat and energy seems not possible
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Spire: This is a visualization nightmare.
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) GagarinMobileBase: I wish this was easy to add. I love the idea of it driving a vehicle across the surface.
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) HabitatMartae: This turns out to be really really tricky. The card is worded different from how wild tags work.
* ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+)  Adhai High Orbit Construction: A lot of work.

### Preludes
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  Survey Mission: It would be a lot of viz work, probably a bit complicated, to be honest. But maybe doable.
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  Consolidation: I love the idea of this card, but it'll be tricky.
* ![#c5f015](https://via.placeholder.com/15/c5f015/000000?text=+)  The New Space Race: Everything here seems doable, including the first generation ruling party. But, hrm, I'm not so sure.

## Bugs:
* See official list of bugs at https://github.com/terraforming-mars/terraforming-mars/issues?q=is%3Aissue+is%3Aopen+%5Bpf%5D
* Martian Culture does not trigger third communication center.
* Communication Center an some event condition breaks the game. I don't know what to do.

FR:
* Consider replacing Lunar Embassy's tags so it includes a Moon tag (replace the Earth tag?)
