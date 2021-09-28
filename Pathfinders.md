## Pathfinders

The Pathfinders fan expansion is under development here, but and if you want to get a taste of it, try it here for fun at http://terraforming-mars-kberg.herokuapp.com.

But keep a few things in mind:

* This implementation includes 60 of the 76 project cards, 10 of the 16 preludes, but no corporation cards and Global events. See below for the project cards not yet included.
  * [This is the implementation being used](https://www.dropbox.com/s/9clquiozumkassy/Terraforming%20Mars%20Pathfinders%20Duststorm%20Edition%20ENG.rar?dl=0). The Moon track comes from (TODO)
* There are no tests, and not every card that I've written has been fully manually tested.

* While the game is Moon compatible, and there are designed planetary tracks out there that take the Moon into account, they're not consistent with the original map, and I very much want to limit when I get into tweaking others' designs. I'm not yet sure how to provide a good experience regardless of which other expansions you include.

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
* Private Security: This card protects resources. I'll get to it.
* Botanical Experience: This is doable, but pretty tricky. It has some "automatic behavior" that is hard to get right, as I'm seeing already with another Pathfinders card with automatic behavior.
* Huygens Observatory: Tricky, but I think I can do it.
* Coordinated Raid: Jut a matter of time.
* Red City: This has interesting rules about greenery spaces. I think it won't be hard, but I just need to focus on it.

These cards _might_ make it in if it's not too disruptive:
* Think Tank: Introduces complicated requirements rules.
* Curiosity Labs: Making the app support one care with two resource types is nearly impossible. (MAYBE I can do it with a proxy card.)

These cards will probably never make it in.
* Martian Transhipment Station: Has a particularly complicated effect.
* Last Resort Ingenuity: Introduces complicated payment rules.
* Crashlanding: Has particularly complicated adjacency rules.
* SpecializedSettlement: Hard to make compatible with Robotic Workforce

## Bugs:

* Martian Culture does not trigger third communication center.
* Communication Center an some event condition breaks the game. I don't know what to do.
* I got to place more delegates than my total supply when I got them from the PF track. I had 10 at the end as Septum
* Upfront draft MC calculation doesn't accurately account for Pathfinder preludes
* Ceres Spaceport didn't trigger Jovian PF track
  * I also took three actions the turn I played it
  * Lunar embassy doesn't show up as a tile
  * And I still have Ceres Spaceport in my hand
* Terraforming control station discounts do not show up in UI, not sure if they were applied(were applied, they just don't show up in the tags part of the ui) 
* Museum of early colonisation reqs says "any ocean, city, greenery" But you actually need greenery of your own (might be city too , not sure)

FR:
* Consider replacing Lunar Embassy's tags so it includes a Moon tag (replace the Earth tag?)
* In the UI the planetary tracks and log should switch places. I feel like i need to constantly scroll up to check log , not as much with planetary tracks. Might be because i'vve so far only played pf on singleplayer with girnomous handsize, so checking every new card i drew its much faster to check the log than your actual hand.

