## Pathfinders

The Pathfinders fan expansion is under development here, but and if you want to get a taste of it, try it here for fun at http://terraforming-mars-kberg.herokuapp.com.

But keep a few things in mind:

* This implementation includes 60 of the 76 project cards, and none of the corporation cards, preludes, and Global events. See below for the project cards not yet included.
* There are no tests, and not every card that I've written has been fully manually tested.
* If the server remains unused for 30 minutes, it will go down, taking all data with it.
* Arabia Terra has been minimally vetted, and the combined spaces, and space bonuses, seem to work.
* The planetary track is on the bottom of the page, and while the core mechanics of it works, Wow. Is. It. Ugly. I'm up for ideas on how to make it compact and fit someplace.

* While the game is Moon compatible, and there are designed planetary tracks out there that take the Moon into account, they're not consistent with the original map, and I very much want to limit when I get into tweaking others' designs. I'm not yet sure how to provide a good experience regardless of which other expansions you include.



### When will it be done? When will the code be available?

Once I have a fuller card library and tests to go with it, and those will take *time*.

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

* All planetary track start at 1 not on ZERO.
* Martian Culture does not trigger third communication center.
