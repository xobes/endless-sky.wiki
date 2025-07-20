That page of ideas I had and other bugs I found and intend to fix:

# Enhancements

- [ ] Add planet name to system name e.g. Rutilicus (New Boston) to make it apparent where you landed, upper right.
- [ ] Journal -- allow capturing player notes
- [ ] Map -- allow capturing notes about systems displayed in the map
- [ ] Uninhabited vs Unexplored are difficult to differentiate, consider lighter gray/white for uninhabited.
- [X] Map, when showing delta prices -- add color ([xobes:trade_map_delta_colors](https://github.com/xobes/endless-sky/tree/trade_map_delta_colors))
- [ ] graph of trade price deltas along selected route, all commodities
- [ ] cargo auto-fill (trade-computer outfit, new outfit type "computer")
- [ ] "battle computer" -- enhanced target selection controls (fleet/escorts/enemies/disabled/friendly)
- [ ] "battle computer" -- sortable listing of all hostiles, and info about them -- not just "nearest", distance, affiliation, friendly/hostile, mass, speed (relative danger) / relative value
- [ ] "battle computer" -- ability to cycle backwards (n for next... p for prev?)
- [ ] "battle computer" -- better feedback for what specific escorts are doing (harvesting, holding, attacking, following)
- [ ] "mission computer" -- sort current missions (profit, mass, bunks, etc.  allow quick identification of most important missions, jumps -- allow identification of nearest missions, time (actual numbers, not blinky lights))
- [ ] "mission computer" -- mission planner; jump jump land, sell, jump, etc.
- [ ] outfitter right-click?  e.g. send to cargo?
- [ ] text area too small 0.10.4 -- updated by 0.10.10 use / -- still may want colored text from escorts
- [ ] landing selector -- hitting L multiple times does eventually work -- in EV it was \
- [ ] landing selection when over top of an unlandable planet, e.g. gas giant -- nuisance, since L is the only selector
- [ ] allow use of spacebar in dialogs (currently only Enter (and i guess, Esc as well))
- [ ] mission icons on ports/planets in port view (upper left, planet displays) -- ought to show an icon to more clearly illustrate where to land for missions

# Bugs

- [ ] cannot click escorted ship in mini-display
- [ ] no visual differentiation between escorts/fighters (owned/controlled) vs escorted ship (not owned/controlled)
- [ ] Shift-J extreme lag
- [/] targeted ship is still selected even when ship has left the system, ought to update to "no target" -- actually the shield indicators disappear, but the ship remains the active target, consider an escort, might be useful to remain targetted.
- [x] The scanner and player ship displays are lacking swizzle [hud_swizzle](https://github.com/xobes/endless-sky/tree/hud_swizzle); [#10783](https://github.com/endless-sky/endless-sky/pull/10783)
- [ ] sell 1 ton -- this is happening because when doing buy all, something (e.g. anomulous mass? or iron ore?) is not being counted in the buy process
- X From Cardea, navigating to Miaplacious (after already travelling the wormhole), only the flagship uses the wormhole, the others jump to Umbral

- X when a ship overheats (and a button is being pressed), the log fills up instantly with "Your ship is overheated"
- X shift-J to jump as a group causes the message to be spammed to the log
- [ ] outfitter can we be more specific about what attribute(s) will be made negative when trying to install an outfit
- X The Tremoros can be purchased, but immediately triggers the "no means of generating energy" warning
- X possibly related to the fact that the <Inductive Extractor?> is misclassified as <Engines> when it should be under <power systems> -- perhaps it's both and this was a tradeoff?
- X when doing the initial avgi mission, i did not travel through the second-to-last required point before i landed, i was still granted the ability to buy ships before I backtracked to that waypoint to then come back and complete the mission. (screenshot)
- X heliarch recon missions are a rip-off
- [ ] player info panel, can we sort by (has jump drive?), distance away? ship class (i want to find my fighters)
- [ ] implement shift modifier to deploy/recall to always recall (consider partially loaded)

- [ ] do the math on enegery/heat -- it's really hard to understand, esp. "max" -- which is a capacity
- X how is corrosion damage different from hull damage -- and can we make that clear in the tool tips?

- [ ] coloration of active job vs other jobs in the "Your current missions" key is unclear (white vs gray) as opposed to the shades of blue

- X "Toggle turret tracking" setting has useless tooltip "Toggle the 'Turret tracking' setting"

- what if every hyperdrive had an escape pod feature? (flip the script) and that would allow you to go back (mission generated) to save your crew?


# For Kicks

- [ ] Space paint -- paint your ship via the outfitter, buy paint to change your swizzle value (https://github.com/Startingfresher/Prism-Plug-in)
- [ ] anti-gravity outfit with negative mass properties (anything in the gravity bubble...) ... inter-dimensional storage
- [ ] tractor beams that attract other ships for capture