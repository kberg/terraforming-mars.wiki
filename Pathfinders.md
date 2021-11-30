## Pathfinders

The Pathfinders fan expansion is under development here, and if you want to get a taste of it, try it here for fun at http://terraforming-mars-kberg.herokuapp.com.

But keep a few things in mind:

* This implementation includes 60 of the 76 project cards, 10 of the 16 preludes, but 6 Corporation cards and the Global events. See below for the project cards not yet included.
  * [This is the implementation being used](https://www.dropbox.com/s/9clquiozumkassy/Terraforming%20Mars%20Pathfinders%20Duststorm%20Edition%20ENG.rar?dl=0). The Moon track comes from (TODO)

### When will it be done? When will it be avalable on terraforming-mars.herokuapp.com?

I cannot imagine this will be ready for any kind of alpha release until December at the earliest.

### What do I want from you?

Feedback! What works? What stinks? What could be better?

## Status

### Project cards:

16 project cards unimplemented:

These cards will probably eventually make it in.
* Wetlands: needs a new tile.
* Geological Expedition: Doable, just needs some careful coding and tests.
* Botanical Experience: This is doable, but pretty tricky. It has some "automatic behavior" that is hard to get right, as I'm seeing already with another Pathfinders card with automatic behavior.
* Huygens Observatory: Tricky, but I think I can do it.
* Coordinated Raid: Jut a matter of time.
* Charity Donation: Just a matter of time.

These cards _might_ make it in if it's not too disruptive:
* Think Tank: Introduces complicated requirements rules.
* Curiosity Labs: Making the app support one care with two resource types is nearly impossible. (MAYBE I can do it with a proxy card.)
* Crashlanding: Has particularly complicated adjacency rules.

These cards will probably never make it in.
* Martian Transhipment Station: Has a particularly complicated effect.
* SpecializedSettlement: Hard to make compatible with Robotic Workforce

## Bugs:

* Martian Culture does not trigger third communication center.
* Communication Center an some event condition breaks the game. I don't know what to do.
* Ceres Spaceport didn't trigger Jovian PF track
  * I also took three actions the turn I played it
  * Lunar embassy doesn't show up as a tile
  * And I still have Ceres Spaceport in my hand
* Terraforming control station discounts do not show up in UI, not sure if they were applied(were applied, they just don't show up in the tags part of the ui) 

FR:
* Consider replacing Lunar Embassy's tags so it includes a Moon tag (replace the Earth tag?)
