The game state is stored in a JSON format. The initial game state looks like the one below.
https://github.com/truewis/TitaniumPolitics/blob/master/assets/json/init.json
Once we have the base game playable, we will randomize the initial game state so that every game plays differently.

**idlePop**: population not assigned to any workplace. This includes children and disabled people, the game currently does not take account of those.

**time**: current time, in multiples of 30 minutes. An hour corresponds to 2 units of time and a day is 48, etc.

**hour, day**: util properties

**timeChanged**: an event called every time a pass in time occurs.

**pop**: current population. This is read-only property. 
If you want to modify the size of a party, modify it in Party class. If you want to modify the number of jobless people, modify idlePop property.

**updateUI**: an event called every time you want to update the information displayed.

**_alertLevel**: unused.

**places**: list of places.

**characters**: list of characters.

**nonPlayerAgents**: list of agents. Each instance of agent corresponds to an instance of a character, which is stored in characters. Agent makes decisions, while character class stores in-game variables. These two are controller and model respectively. (MVC pattern)

**playerAgent**: name of the character which player controls. All other characters should have a corresponding nonPlayerAgent.

**parties**: list of parties.

These values must be modified through getters and setters. 

**_mutuality**: a number attached to each ordered pair of characters. 50 means neutral, 0 means enemies, 100 means friends. 
**_partyMutuality**: a number attached to each ordered pair of parties. 50 means neutral, 0 means enemies, 100 means friends. 

Meeting can be scheduled anytime, and can discuss informal matters. Conference is scheduled regularly by a party, and can only discuss formal matters.
Specific topics like budget can be only discussed in the conference with the appropriate subject.
Otherwise they are the same.

**ongoingMeetings**: meetings that are currently taking place.
**ongoingConferences**: meetings that are currently taking place.

**budget**: party name is the key, amount of allocated Water is the value. The budget is proposed and executed every 15 days, delivering the specified amount of water and ration to the home base of each party.

**informations**: List of information.

Those two resources are not bound to a specific place. All other resources belong to a place.
**floatingResources**: resources that are literally floating on the air: usually water, oxygen, etc.
**marketResources**: resources that are distributed among the public.