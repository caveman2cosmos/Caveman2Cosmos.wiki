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
  - Reset all plot visibility (this is weird, and marked as a hack)
  - Python `PreEndGameTurn` event
  - Clear a couple of UI flags: end turn message and unit moved
  - Update AI autoplay counters
  - Python `EndGameTurn` event
  - Increment game turn counter:
    - Update date
    - Recreate building commerce cache for all cities for all players (this can be cached as it would not change during a turn, however it could follow a lazy update pattern instead)
    - Set dirty flags: score, turn timer (UI flag), game data (UI flag)
  - Increment "elapsed" game turn counter (not sure how this differs from the normal game turn counter)
  - If doing MP simultaneous turns:
    - Set all players turns active (in a random order, I guess to remove order dependant benefits like building wonders first etc.)
  - Else if doing simultaneous team turns:
    - Set turn active for first team with an alive player
  - Else
    - Set turn active for first alive player (Pitboss is handled here but I'm not detailing it now)
  - Update Increasing Difficulty
  - Update Flexible Difficulty
  - Update Final Five
  - Update High to Low
  - Reset previous peace offer flags for all players
  - Found corporations
  - Check for victory conditions
  - Set UI texture flag dirty (why here and now?)
  - Tell EXE to do turn (don't know what this actually does!)
  - Tell EXE to do autosave
* Update score
* Update moves:
  - If doing MP simultaneous turns then randomize player ordering
  - For each alive player with turn active:
    - If player is human:
      - If the player has auto moving units:
        - If the player has any ready but not automated units then do [AI Unit Update](#ai-unit-update) for the player now
      - [Update Missions](#update-missions) for all player unit groups
      - (WIP left off at CvPlayerAI.cpp line 1875)


# AI Unit Update
Runs on player
Introduces something called the group cycle. (Not sure what it is yet!)
- Do delayed death for all selection groups
- If the player doesn't have a unit currently busy:
  - Split up all groups in the group cycle
  - Do [AI Group Update](#ai-group-update) for each group in the group cycle (in movement priority order if the player is AI, otherwise in default order)

# AI Group Update
Called on groups.
- Return immediately if the group isn't AI controlled (owned by non-human player, OR automated by player)
- Set force update flag if non-human player and not cargo (so AI will reevaluate best mission for units every turn)
- If forcing update:
  - Clear current mission
  - Set activity to awake
  - Clear force update flag
  - Cancel any in progress group attack (how can it be possible to be here while in the middle of a group attack? Its a bit weird)
- Reset caches for edge costs (pathfinding)
- While the group is doing a group attack or has units ready to move:
  - Do direct [Group Attack](#group-attack)

# Group Attack
This function and DCM Group Stack Attack look basically identical...

- If DCM Stack Attack is enabled then do [DCM Group Stack Attack](#dcm-group-stack-attack) and return
- If this is a move-attack action we regenerate the path to the target plot (which might be non-adjacent) and select the first plot in the path as our target for this function
- If we can actually attack (target plot is adjacent or we are air units, flags are set correct etc.)
  - If we have a best attacker:
    - Select best defender in target plot, revealing a stealth defender if necessary
    - Abort now if human and target plot isn't visible (we can do this earlier in the function...)
    - Declare war now if we cannot enter the target plot without doing so, and are ready to do so (plan is ready etc.)
    - Mark target plot for battle effects (plot damage)
    - If DCM Attack Support is enabled then do it now for attackers and defenders (bombardment, air-strikes etc.)
    - Attack Loop (what is the actual intent of this loop?):
      - If we don't have a valid attacker then we are done
      - If there is no defender, try and reveal a stealth defender
      - If the attack odds of the current attacker are < 68 (percent I guess?) and it's not a stealth unit defending and not a human attacking (why?):
        - If there are no bombard units left then choose a sacrificial unit as the attacker
        - Otherwise do a round of bombardment and restart the loop
        - Callback to Python `doCombat` if it is enabled. If this happens then the loop is exited (this call is probably incoherent, it doesn't appear to consider any of the stuff we just calculated above, perhaps we can remove it?)
        - If there is a defender then attack the plot
        - WIP CvSelectionGroup.cpp (line 5488) Need to try and understand the purpose of the attack loop better though. Perhaps refactor out the complicated logic..

# DCM Group Stack Attack
Code in this is particularly incoherent, after refactoring this explanation will probably be a lot simpler.
- If attack is possible this turn (within range etc.):
  - Select best attacker
    - If there is no non-stealth defender then reveal the best stealth defender for the current attacker (only if the target plot isn't a city though?)
      - This locks in the first attacker
    - If attacker is human then abort now if the target plot isn't visible, unless using air units (this could be done way earlier)
    - Select best defender
    - Declare war now if we cannot enter the target plot without doing so, and are ready to do so (plan is ready etc.)
    - Mark target plot for battle effects (plot damage)
    - If DCM Attack Support is enabled then do it now for attackers and defenders (bombardment, air-strikes etc.)
    - Attack loop:
      - Select best attacker unless we locked it in already above due to a stealth unit being revealed (not sure why this is logically correct though? perhaps it is redundant or a premature optimization)
      - If we don't have a valid attacker then we are done
      - If there is no defender, try and reveal a stealth defender
      - If the attack odds of the current attacker are < 68 (percent I guess?) and it's not a stealth unit defending and not a human attacking (why?):
        - If there are no bombard units left then choose a sacrificial unit as the attacker
        - Otherwise do a round of bombardment and restart the loop
      - Callback to Python `doCombat` if it is enabled. If this happens then the loop is exited (this call is probably incoherent, it doesn't appear to consider any of the stuff we just calculated above, perhaps we can remove it?)
      - Attack plot with selected attacker.
      - If the group is AI or human automated then set `group attack` flag on the group and exit

# Update Missions
Runs on a unit group
- If the group is in danger then clear the mission so the player can reconsider (e.g. workers that wake up when enemy are near)
- Otherwise if the mission isn't started then start it:
    - Flag the group as either doing a mission or about to do one (if not all the units can move currently)
    - If the mission is actually doable:
    - For a lot of missions only the activity state of the group needs to be set (e.g. sleep, heal, sentry, etc.)
    - Otherwise if its a Pillage mission there is custom behaviour here
    - For other mission types that involve moving: 
        - Best unit is selected for the mission if applicable (only ambush uses this)
        - Perform mission for each unit in the group (or only the best if one was selected)
        - Most missions here are implemented as a unit function, there are many (probably mission implementations should be a type, implementing them on the unit itself is clunky and inflexible)
    - If the plot is visible on screen then update mission timer for animation
    - If nuke was exploded then always set animation timer (probably we always want it visible for player)
    - If the group is now NOT busy (i.e. in the middle of an attack animation) then delete the mission if it is over, or continue it as below
- Otherwise **continue the mission**:
    - (lots of error condition checks that should be asserts instead)
    - If its a move mission and all units can move:
    - If the mission was created on this turn or flagged to ignore enemy then just do the move and all units can move then do it
    - Else if the mission is flagged to reconsider when leaving players territory or nearing enemy units then do the move if safe, otherwise abort the mission
    - If all units can move then try and do your mission (move missions of a few kinds are implemented here, including unit pickup)
    - Show moves to player if appropriate
    - If the mission was completed:
    - Select next unit if human player is doing the moving
    - Pop the mission off the queue
    - If no units in this group can move and there isn't already a mission pushed, then push a skip mission
    - Otherwise:
    - If all the units in the group can still move then jump back up and **continue the mission** again, incrementing the step count
    - Otherwise if the group isn't busy (animations) and human player is active then cycle the selection (so player can move the next unit)

