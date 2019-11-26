A break down of what the game does during a turn.

`CvGame::update()` - the main entry point
* Update plot paging
* Optional first time initialization, happens once after a game is loaded (this should be moved somewhere more appropriate if possible, like the initialization functions) 
  - plot groups hash update
  - great wall update
  - city visibility update
  - game option constraint enforcement
  - some fairly arbitrary looking caching of specific CvInfoBase type indices (we could probably just generate code for this to get lookup speed improvement for all types)
  - some other caching that should probably be done elsewhere, or lazily
* Another **one time** initialization of player specific SM values (this is broken, see #275)
* ### Begin time sliced turn
* Python `gameUpdate` event is sent
* Autosave happens if its the first time slice
* If no player turns are started then start a turn:
  - Reset some global caches: shrines (?) and cultural victory
  - Update scores
  - Update and apply all properties
  - Deals update: verify they are valid, and update AI scores for them
  - Do turn for each team:
    - Increment some counters that indicate times that certain states have existed between teams (e.g. war, peace, contract, pacts etc.)
    - Do barbarian update (document this separately)
    - Decrement some counters that indicate how long certain states should remain between certain teams (espionage)
    - Update allow-tech-trading flag for every tech based on the tech brokering flag (this should be done more sensibly, this is overkill, why not just check the option as well when you check the flag?)
    - Decay war-weariness vs all other teams
    - Globe circumnavigation check
    - Update worst enemy of this team
    - Update team players area targets - each land area has a target city in it, this will be recalculated at 33% chance per turn (seems arbitrary, how about scaling this by game speed and making it more consistent?)
    - AI only: do war planning (document this separately)
  - Do turn for each map plot:
    - Update counters for ownership duration
    - Update improvement counter and apply upgrades
    - Heal defense damage
    - Clear bombard flag
    - Feature update:
      - Decay battle effects
      - Remove feature based on chance
      - Add feature based on chance
    - Culture update:
      - Apply culture from improvements (super forts)
      - Trigger revolts in undefended super forts (it only requires one defending unit to stop revolt entirely, this seems a bit gamey, it should be a probability modifier)
      - Trigger revolts in cities
    - Move all units to valid plots (or delete them if this is impossible - seems harsh, how about just teleport to capital?)
    - Apply claims from units
    - Apply resource depletion 
    - Clear ownership of dead players
  - Create barb cities
  - Create neanderthal cities (it uses a bool flag in the barb city function, fix this)
  - Create barb units
  - Create NPC spawns (after enough time has passed from the game start)
  - Apply global warming
  - Found new religions
  - Found new corporations
  - Do council votes
  - Reset all plot visibility (this is weird)