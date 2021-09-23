## Pathfinders

The Pathfinders fan expansion is under development here, but and if you want to get a taste of it, try it here for fun at http://terraforming-mars-kberg.herokuapp.com.

But keep a few things in mind:

* This implementation includes 60 of the 76 project cards, 10 of the 16 preludes, but no corporation cards and Global events. See below for the project cards not yet included.
  * [This is the implementation being used](https://www.dropbox.com/s/9clquiozumkassy/Terraforming%20Mars%20Pathfinders%20Duststorm%20Edition%20ENG.rar?dl=0). The Moon track comes from (TODO)
* There are no tests, and not every card that I've written has been fully manually tested.
* If the server remains unused for 30 minutes, it will go down, taking all data with it.
* Arabia Terra has been minimally vetted, and the combined spaces, and space bonuses, seem to work.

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
* Arabia Terra is lacking the data and science resource grants.
* Crew Training gave neither money or tags, it did move two steps on the Pathfinder track though, 
*   Crew Training does not work at all - no mc pro tags given -imo it gave 2 tr instead
* Pollinators is not working. I can not add animals with an action to this card
* I got to place more delegates than my total supply when I got them from the PF track. I had 10 at the end as Septum
* Map 2 floater placement bonus only gave me one floater
* venus track: step11 giving a floater to the player does not work

```

Dyson : it does not have an action - pay 2 ti to raise energy prod
  :clock2:Simon used TERRAFORMING CONTROL STATION action
  message: ${0} spent 1 steel and 1 energy to gain 3 plants., ()
  Simon: it shoudl not have an action :stuck_out_tongue: and it did cost me dearly
  Simon: it gave me 3 plants, lol

Simon: TERRAFORMING CONTROL STATION does not give also Venus and Mars -2 discount :frowning:
 "Dyson Screens": Is indeed a blue card, but your's has no effect or action on it, this action is missing [7:33 AM] Borbarad: "Floater Urbanism": The minus sign in front of the floater is not neceassary and should be remove. Because it is in front of the red action arrow its clear that is the cost for the action, and costs has no minus in front of (see as well "Economic Espionage")
[8:28 AM] k9: OK thanks!
[8:29 AM] k9: The new track is so pretty!
[8:30 AM] Borbarad: I continue :slight_smile: Yes the tracks are very nice. Today in the evening we will play TFM with patfinder again and test them out and the all (new) cards
] Borbarad: "Kickstarter": There is a delegate icon, this must be deleted! Instead a new icon may be put there for the increase of the tracks!
[8:34 AM] Borbarad: "Lunar Embassy": This has no mars tag on, it has jovian tag instead. But i would prefer it should have the moon tag instead.
[8:36 AM] Borbarad: "Public Sponsernd Grant": City-, ? or planetary tags shall not included in the choice, but in the text the text are included not excluded!!! I don't know what is implemented.
[8:38 AM] Borbarad: "Secret Labs" In my version it has 1 VP(fix) on the card beside the choices. The card should have that 1VP.

```